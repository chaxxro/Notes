# list

Redis 3.2 之后，List 类型的底层编码已由 quicklist 替代，不再使用纯双向链表。但 `list` 结构在 Redis 内部仍有使用（如客户端列表、发布订阅的订阅者列表等）

## 双向链表数据结构

```cpp
// 双向链表
typedef struct listNode {
    struct listNode *prev;
    struct listNode *next;
    void *value;
} listNode;

// 迭代器指向下一个节点
typedef struct listIter {
    listNode *next;
    int direction;
} listIter;

// 双向无环
typedef struct list {
    listNode *head;
    listNode *tail;
    void *(*dup)(void *ptr);  // 节点值复制函数
    void (*free)(void *ptr);  // 节点值释放函数
    int (*match)(void *ptr, void *key);  // 节点值比较函数
    unsigned long len;
} list;
```

头节点和尾节点并不相连，它是一个无环链表

## 优缺点

1. 获取某个节点的前置节点或后置节点的时间复杂度只需 O(1)
2. 获取链表的表头节点和表尾节点的时间复杂度只需 O(1)
3. 提供了链表节点数量 `len`，所以获取链表中的节点数量的时间复杂度只需 O(1)
4. 使用 `void*` 指针保存节点值，可以保存各种不同类型的值
5. 内存不连续，无法很好利用 CPU 缓存
6. 内存开销较大，每个节点需要额外存储 `prev`、`next` 两个指针（各 8 字节），对于小数据来说指针开销占比很高