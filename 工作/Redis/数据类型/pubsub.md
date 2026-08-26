# pub/sub

提供了基于发布订阅模式的消息机制，消息发布者和订阅者不进行直接通信，发布者客户端向指定的频道发布消息，订阅该频道的每个客户端都可以收到该消息

![](pubsub.assets/01.png)

## 局限

- 无持久化：消息不会存储，发后即忘
- 无 ACK 机制：无法确认消费者是否成功处理
- 无消费者组：无法实现负载均衡式消费（每个订阅者都收到全量消息）
- 无消息积压能力：如果消费者处理慢，消息会堆积在输出缓冲区，可能导致客户端被断开（client-output-buffer-limit pubsub 配置）
- 集群模式下的限制：Pub/Sub 消息不会跨 slot 路由，在 Redis Cluster 中消息会广播到所有节点

## 使用场景

- 简单 MQ 功能，实现上下游的解耦

## 命令

```sh
# 订阅一个或多个频道
SUBSCRIBE channel [channel ...]
# 按模式订阅频道，支持通配符
# *：匹配任意数量的字符（包括零个）
# ?：匹配单个字符
# [...]：匹配括号内的任一字符
PSUBSCRIBE pattern [pattern ...]

# 退订指定频道
# 默认取消所有订阅
UNSUBSCRIBE [channel ...]
# 取消模式订阅
PUNSUBSCRIBE [pattern ...]

# 发送消息
# 返回的是接收这条消息的订阅者数量
PUBLISH channel message

# 查看 Pub/Sub 系统的状态信息
# 列出当前至少有一个订阅者的活跃频道（支持 pattern 过滤）
PUBSUB CHANNELS [pattern]
# 返回指定频道的订阅者数量
PUBSUB NUMSUB [channel [channel ...]]
# 返回当前模式订阅的数量（PSUBSCRIBE 的总数）
PUBSUB NUMPAT
```

## 使用案例

```sh
# === 终端 1：订阅配置变更频道 ===
SUBSCRIBE config:update
# 等待消息...

# === 终端 2：订阅所有以 config: 开头的频道 ===
PSUBSCRIBE config:*
# 等待消息...

# === 终端 3：发布配置变更通知 ===
PUBLISH config:update '{"key":"max_connections","value":1000,"operator":"admin"}'
# 返回：2（2 个订阅者收到消息）

# 终端 1 收到：
# message, config:update, {"key":"max_connections","value":1000,"operator":"admin"}

# 终端 2 收到：
# pmessage, config:*, config:update, {"key":"max_connections","value":1000,"operator":"admin"}

# 发布另一个频道的消息
PUBLISH config:reload '{"service":"gateway","timestamp":1672531200}'
# 返回：1（只有终端 2 通过模式匹配收到）

# 查看活跃频道
PUBSUB CHANNELS config:*
# 返回：config:update, config:reload
```