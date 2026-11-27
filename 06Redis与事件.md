# Redis 与事件

凌霄引入 Redisson Starter，并直接使用 jefw 的缓存、分布式锁和键过期事件。要使用这些功能，先在 `application.yml` 指定 Redis 连接。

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

## 写入有有效期的缓存

`RedisUtil` 随 Spring 应用初始化后，业务方法可按键读写。下面将订单状态缓存 60 秒，再按字符串读回。

```java
import com.jastarwang.jefw.redis.RedisUtil;

String key = "order:status:" + orderNo;
RedisUtil.set(key, "待支付", 60);
String status = RedisUtil.get(key, String.class);
```

键已过期或不存在时，上面的 `get` 返回 `null`。缓存读写和分布式锁的完整用法见 [jefw Redis 与分布式锁](https://github.com/jastar-wang/jefw/wiki/03Redis与分布式锁)。

## 在键过期时处理订单

过期通知需要 Redis 服务端和应用分别开启。先在 Redis 配置中启用过期键事件，例如 `notify-keyspace-events Ex`。如果已有通知配置，在原值中保留其他业务需要的标记。托管 Redis 可通过实例参数配置。

应用默认关闭订阅。在 `application.yml` 中将订阅打开。

```yaml
jefw:
  redis:
    expiration:
      enabled: true
```

在 Spring 管理的 Bean 中监听 `RedisKeyExpiredEvent`。例如应用为待支付订单写入一个形如 `order:pay:1001` 的限时键，下面的方法在收到通知后按订单号核对并关闭仍待支付的订单。示例中的 `orderService` 由应用提供。

```java
import com.jastarwang.jefw.redis.event.RedisKeyExpiredEvent;
import org.springframework.context.event.EventListener;

@EventListener
public void onRedisKeyExpired(RedisKeyExpiredEvent event) {
    String prefix = "order:pay:";
    if (event.key().startsWith(prefix)) {
        orderService.closeIfUnpaid(event.key().substring(prefix.length()));
    }
}
```

监听器订阅 `__keyevent@*__:expired`，覆盖该连接上所有逻辑库的过期频道。`event.key()` 是过期键名，`event.channel()` 包含逻辑库编号，例如 `__keyevent@0__:expired`。需要区分库时，同时检查频道。此时键已过期，用键名定位订单，再从数据库读取最新状态。

过期通知可能延迟，应用离线时也可能漏收，多个在线实例还可能同时处理同一个键。关单等业务应在数据库中检查订单状态、保证重复处理安全，并用定时扫描等机制补处理遗漏记录。

## 哪些功能依赖 Redis

| 场景 | 条件 |
| --- | --- |
| 使用 `RedisUtil` 缓存 | `jefw.redis.cache.enabled` 默认开启，需要可用的 Redis 连接 |
| 使用 `DistributedLock` | `jefw.redis.lock.enabled` 默认开启，默认实现需要 `RedissonClient` |
| 订阅键过期事件 | 单独设置 `jefw.redis.expiration.enabled=true`，需要 `RedisConnectionFactory` 和服务端通知 |
| 防重复提交 | 只在调用注解方法时使用 `StringRedisTemplate`，可单独关闭 jefw 缓存 |
| 微信小程序取手机号 | 需要 `RedisUtil` 缓存访问令牌。小程序登录、公众号网页授权可以单独使用 |

**应用完全不用 Redis 时**，在 `spring.autoconfigure.exclude` 中加入 `org.redisson.spring.starter.RedissonAutoConfigurationV2`，跳过启动时创建 Redisson 客户端。只关闭 `jefw.redis.cache.enabled` 仍会初始化客户端。完整配置见[快速开始](01快速开始)。
