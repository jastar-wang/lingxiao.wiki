# Redis 与事件

Lingxiao 复用 `jefw` 的 `RedisUtil`，并补充 Redis Key 过期事件。防重复提交和微信 `access_token` 缓存也依赖 Redis。

## 基础配置

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      database: 0
      password: ${REDIS_PASSWORD:}
      timeout: 3s
```

连接成功后，可按 `jefw` 的接口使用 `RedisUtil`。完整 API 见 [jefw GitHub Wiki](https://github.com/jastar-wang/jefw/wiki)。

## Key 过期事件

Lingxiao 会创建 Redis 消息监听容器，并把 Redis 的 Key 过期消息发布为 Spring 事件 `RedisKeyExpiredEvent`。

监听示例：

```java
@Component
public class OrderTimeoutListener {
    @EventListener
    public void onRedisKeyExpired(RedisKeyExpiredEvent event) {
        String key = event.getKey();
        String channel = event.getChannel();
        if (key.startsWith("order:pay:")) {
            // 查询订单状态，再执行超时关闭
        }
    }
}
```

事件字段：

| 字段 | 说明 |
| --- | --- |
| `key` | 已过期的 Redis Key |
| `channel` | Redis 发布该消息的频道 |

Redis 默认可能不发送 Keyspace 通知。需要在 Redis 服务端启用过期事件，例如：

```text
notify-keyspace-events Ex
```

具体设置方式取决于 Redis 的部署环境；托管 Redis 应在控制台修改参数。修改后先在测试环境验证。

## 可靠性边界

Redis Key 过期通知属于即时消息，不是可靠队列：

- 应用离线时可能错过事件。
- 集群、故障转移和配置变更可能影响通知。
- 过期时间到达与消息实际发出之间可能有延迟。

因此，关单、释放库存等关键业务应额外使用定时补偿、延迟队列或数据库扫描。事件处理器也应先检查当前业务状态并保证幂等。

## 与其他功能的关系

| 功能 | Redis 不可用时 |
| --- | --- |
| 普通数据访问、异常、邮件 | 不依赖 Redis，可独立使用 |
| `@RequestRepeatLimit` | 无 `RedisUtil` Bean 时切面不会创建；运行中断连会导致 Redis 操作失败 |
| `WeixinDevService` | 无法正常缓存和取得 `access_token` |
| `RedisKeyExpiredEvent` | 无法接收事件 |

不需要 Redis 时，建议同时关闭防重复提交，且不要启用微信服务：

```yaml
jefw:
  lingxiao:
    request:
      repeat-limit:
        enabled: false
  weixin:
    enabled: false
```
