# atomic

## 原子操作的保证与边界

对同一个原子对象执行的原子操作，其他线程不会观察到原子操作的中间状态。并发原子访问本身不会因为同时读写该原子对象而产生数据竞争。

原子操作可以是：

- 读操作，如 `load()`；
- 写操作，如 `store()`；
- 读-修改-写操作，如 `exchange()`、`compare_exchange_*()` 和 `fetch_add()`。

但是，原子对象只保证相应操作的原子性，不会自动保证整个并发协议正确：

- 分别修改多个原子对象，不等于把它们作为整体原子修改；
- `load()` 后再根据结果 `store()` 是两个操作，不是一个原子事务；
- atomic 不能自动解决 ABA、对象生命周期和安全内存回收；
- 原子类型不保证 lock-free，也不保证一定比互斥量更高效；
- 即使所有操作都使用 `memory_order_seq_cst`，错误的状态机和发布协议仍然可能失败。

`std::atomic` 对象不可复制、不可移动，但可以通过 `load()` 取得其中的值，通过 `store()` 或从 `T` 赋值来修改其中的值。

## std::atomic

### 支持的类型

`std::atomic<T>` 的主模板要求 `T` 是 cv 未限定类型，并满足标准规定的平凡复制及复制、移动构造和赋值要求。核心约束包括：

```cpp
std::is_trivially_copyable_v<T>
std::is_copy_constructible_v<T>
std::is_move_constructible_v<T>
std::is_copy_assignable_v<T>
std::is_move_assignable_v<T>
```

不能用“连续内存”“可以调用 `memcpy`”或“没有虚函数”单独替代这些标准约束。即使 `std::atomic<T>` 合法，该类型也不一定由无锁指令实现。

标准库还提供：

- 整数、字符、布尔等类型的别名，如 `std::atomic_int`、`std::atomic_bool`；
- 指针特化 `std::atomic<T*>`；
- C++20 的浮点类型特化；
- C++20 的 `std::atomic<std::shared_ptr<T>>` 和 `std::atomic<std::weak_ptr<T>>` 特化。

C++11 已为 `std::shared_ptr` 提供原子自由函数，但不能把 C++20 的智能指针 atomic 特化写成 C++11 已有的普通形式。

### 初始化

通常应显式给出初始值：

```cpp
#include <atomic>

std::atomic<int> count{0};
std::atomic<bool> ready{false};
std::atomic<int*> pointer{nullptr};
```

C++11 至 C++17 中，默认构造的 `std::atomic<T>` 除静态或线程存储期对象的零初始化外，不会初始化所包含的值。C++20 起，默认构造会用 `T()` 初始化底层值。

旧代码可能使用 `std::atomic_init()` 初始化默认构造的原子对象。该函数本身不是原子操作，并从 C++20 起弃用；现代 C++ 通常直接使用带初始值的构造方式。

使用一个普通值进行赋值等价于原子 `store()`，返回的是写入值的副本，而不是原子对象的左值引用：

```cpp
std::atomic<int> value{0};

int assigned = (value = 42);  
// 等价于 store(42, std::memory_order_seq_cst)
```

### lock-free 判断

原子接口不代表实现一定无锁。可以在运行期查询某个原子对象：

```cpp
object.is_lock_free();
```

C++17 起还可以在编译期查询某个原子类型是否在所有支持的对象上始终无锁：

```cpp
std::atomic<T>::is_always_lock_free
```

```cpp
#include <atomic>
#include <cstdint>
#include <iostream>

int main() {
    std::atomic<std::uint64_t> value{0};

    std::cout << std::boolalpha
              << value.is_lock_free() << '\n'
              << std::atomic<std::uint64_t>::is_always_lock_free
              << '\n';
}
```

输出取决于目标架构、类型大小与对齐、ABI 和标准库实现，不能记录为固定结果。一个原子对象无锁，也不能证明使用它构造的整个算法满足 lock-free 进展保证。

## 基本操作

原子成员函数默认使用 `std::memory_order_seq_cst`。显式指定更弱的内存序前，必须先证明其仍能建立协议所需的排序和同步关系。

### 合法内存序

| 操作类型 | 可用内存序 |
|---|---|
| 纯读 `load` | `relaxed`、`consume`、`acquire`、`seq_cst` |
| 纯写 `store` | `relaxed`、`release`、`seq_cst` |
| 读-修改-写 | `relaxed`、`consume`、`acquire`、`release`、`acq_rel`、`seq_cst` |

例如，`store(memory_order_acquire)` 和 `load(memory_order_release)` 都不是合法组合。

### load 与 store

```cpp
T load(std::memory_order order =
       std::memory_order_seq_cst) const noexcept;

void store(T desired,
           std::memory_order order =
               std::memory_order_seq_cst) noexcept;
```

`load()` 原子地读取当前值，`store()` 原子地写入新值。它们是否同时发布或接收其他普通内存操作，取决于所使用的内存序以及读操作实际观察到哪个写操作。

```cpp
#include <atomic>
#include <cassert>
#include <thread>

int data = 0;
std::atomic<bool> ready{false};

void produce() {
    data = 42;
    ready.store(true, std::memory_order_release);
}

void consume() {
    while (!ready.load(std::memory_order_acquire)) {
    }
    assert(data == 42);
}

int main() {
    std::thread producer(produce);
    std::thread consumer(consume);

    producer.join();
    consumer.join();
}
```

这里 acquire load 读取到 release store 写入的 `true` 后，生产线程中此前对 `data` 的写入对消费线程可见。详细推导参见内存模型文档。

### exchange

`exchange()` 原子地写入新值并返回修改前的值，是一次读-修改-写操作：

```cpp
T exchange(T desired,
           std::memory_order order =
               std::memory_order_seq_cst) noexcept;
```

```cpp
std::atomic<int> state{1};
int previous = state.exchange(2);
// previous == 1，state.load() == 2
```

### compare_exchange

比较交换（CAS）把原子对象的当前值与 `expected` 比较：

```cpp
bool compare_exchange_weak(
    T& expected,
    T desired,
    std::memory_order success,
    std::memory_order failure) noexcept;

bool compare_exchange_strong(
    T& expected,
    T desired,
    std::memory_order success,
    std::memory_order failure) noexcept;
```

- 比较成功：把 `desired` 写入原子对象，返回 `true`，这是一次读-修改-写操作，使用 success 内存序；
- 比较失败：不修改原子对象，把原子对象的当前值写回 `expected`，返回 `false`，这是一次读操作，使用 failure 内存序。

因此，`expected` 是输入输出参数，而不是只读的预期值。

```cpp
#include <atomic>
#include <cassert>

int main() {
    std::atomic<int> value{10};
    int expected = 10;

    bool succeeded = value.compare_exchange_strong(
        expected, 20);

    assert(succeeded);
    assert(value.load() == 20);
    assert(expected == 10);

    expected = 10;
    succeeded = value.compare_exchange_strong(
        expected, 30);

    assert(!succeeded);
    assert(value.load() == 20);
    assert(expected == 20);
}
```

`compare_exchange_weak()` 允许在值相等时虚假失败，因此适合本来就需要循环重试的代码。在某些平台上它可能更高效，但标准不保证 weak 一定比 strong 更快。

```cpp
int expected = value.load(std::memory_order_relaxed);

while (!value.compare_exchange_weak(
    expected,
    expected + 1,
    std::memory_order_relaxed,
    std::memory_order_relaxed)) {
    // 失败后 expected 已被更新为 value 的当前值。
}
```

failure 内存序不能是 `memory_order_release` 或 `memory_order_acq_rel`；在 C++17 之前，它也不能强于 success 内存序。只传入一个内存序的重载会自动为失败路径推导合法的较弱内存序：`acq_rel` 对应 `acquire`，`release` 对应 `relaxed`，其他情况使用同一内存序。

CAS 不调用 `operator==`。C++20 前主要比较对象表示，C++20 起按值表示比较；具有填充位或多种对象表示的类型仍需特别谨慎。

### fetch 操作

除 `bool` 外的整数原子类型，支持以下读-修改-写操作：

```cpp
fetch_add();
fetch_sub();
fetch_and();
fetch_or();
fetch_xor();
```

这些操作返回修改前的值：

```cpp
std::atomic<int> counter{10};
int previous = counter.fetch_add(
    5, std::memory_order_relaxed);

// previous == 10，counter.load() == 15
```

原子指针支持 `fetch_add()` 和 `fetch_sub()`；C++20 的浮点原子特化也支持 `fetch_add()` 和 `fetch_sub()`。普通自定义 `std::atomic<T>` 不会自动拥有全部 `fetch_*` 接口。

## 原子指针

`std::atomic<T*>` 可以原子地读写指针，并对指针执行 CAS 和按元素步长的加减：

```cpp
#include <atomic>
#include <cassert>

int main() {
    int values[4]{};
    std::atomic<int*> cursor{values};

    int* previous = cursor.fetch_add(1);

    assert(previous == values);
    assert(cursor.load() == values + 1);
}
```

指针值的原子性不能保护它所指对象的生命周期。即使 CAS 成功，另一个线程也可能已经回收或复用了指向的对象，因此无锁指针结构仍需使用 hazard pointer、epoch reclamation、引用计数或其他安全回收方案。

## std::atomic_flag

`std::atomic_flag` 是标准保证始终 lock-free 的原子布尔标志。它的核心操作是：

```cpp
flag.test_and_set();
flag.clear();
```

`test_and_set()` 原子地把标志设置为 set，并返回修改前的状态。两次 `clear()` 之间，只有第一个观察到 clear 的调用返回 `false`；这不表示该对象在整个生命周期内只能成功设置一次。

C++11 至 C++17 中应使用 `ATOMIC_FLAG_INIT` 初始化为 clear：

```cpp
std::atomic_flag flag = ATOMIC_FLAG_INIT;
```

C++20 起，默认构造的 `std::atomic_flag` 处于 clear 状态。

```cpp
#include <atomic>
#include <iostream>
#include <thread>
#include <vector>

std::atomic_flag winner = ATOMIC_FLAG_INIT;

void compete(int id) {
    if (!winner.test_and_set()) {
        std::cout << "winner: " << id << '\n';
    }
}

int main() {
    std::vector<std::thread> threads;

    for (int id = 0; id < 10; ++id) {
        threads.emplace_back(compete, id);
    }

    for (std::thread& thread : threads) {
        thread.join();
    }
}
```

胜出的线程没有固定顺序。`atomic_flag` 可以构造自旋锁，但自旋锁可能浪费 CPU、缺乏公平性，也不能因此替代一般场景中的互斥量。

## C++20 扩展

### wait 与 notify

C++20 为原子类型和 `atomic_flag` 增加了等待与通知操作：

```cpp
object.wait(old_value);
object.notify_one();
object.notify_all();
```

`wait(old_value)` 在原子值仍等于 `old_value` 时等待，并在返回前重新检查值。通知本身不携带业务状态，也不替代发布所需的原子写操作和内存序。

```cpp
#include <atomic>
#include <cassert>
#include <thread>

int data = 0;
std::atomic<bool> ready{false};

void produce() {
    data = 42;
    ready.store(true, std::memory_order_release);
    ready.notify_one();
}

void consume() {
    ready.wait(false, std::memory_order_acquire);
    assert(data == 42);
}

int main() {
    std::thread consumer(consume);
    std::thread producer(produce);

    consumer.join();
    producer.join();
}
```

这里建立同步的是 release store 与观察到该值的 acquire wait，`notify_one()` 只负责提示等待者重新检查值。

### std::atomic_ref

`std::atomic_ref<T>` 可以对一个已经存在的 `T` 对象执行原子操作，而不改变该对象的声明类型：

```cpp
#include <atomic>

alignas(std::atomic_ref<int>::required_alignment) int value = 0;
std::atomic_ref<int> reference(value);
reference.fetch_add(1, std::memory_order_relaxed);
```

被引用对象必须满足类型、生命周期和 `required_alignment` 对齐要求。在存在指向同一对象的 `atomic_ref` 期间，对该对象的并发访问必须遵守 `atomic_ref` 的规则，不能同时混用普通非原子访问。

### 智能指针特化

C++20 在 `<memory>` 中提供：

```cpp
#include <atomic>
#include <memory>

std::atomic<std::shared_ptr<T>>
std::atomic<std::weak_ptr<T>>
```

它们使智能指针对象本身的读取、替换和 CAS 成为原子操作。引用计数控制块本来就支持不同 `shared_ptr` 实例之间的并发操作，但若多个线程并发读写同一个 `shared_ptr` 对象，仍需使用这些原子接口或其他同步手段。

## atomic_thread_fence

```cpp
std::atomic_thread_fence(std::memory_order order);
```

线程栅栏不直接读写某个原子对象，而是在当前线程中施加内存排序约束。但是，fence 本身不会独立建立跨线程同步，也不是“所有变量的全局同步点”。它仍然需要通过原子读写以及读操作实际观察到的写操作，把两个线程连接起来。

常见同步形式包括：

- release fence 与另一个线程的 acquire 原子操作配合；
- release 原子操作与 acquire fence 配合；
- release fence、作为载体的原子读写和 acquire fence 配合。

`memory_order_seq_cst` fence 参与顺序一致操作的单一全序，但不意味着所有普通内存操作都自动获得全局顺序。fence-atomic、atomic-fence 和 fence-fence 的准确同步条件参见内存模型文档。

`std::atomic_signal_fence()` 主要约束编译器相对于同线程信号处理程序的重排，不用于建立普通线程之间的硬件同步。

## 使用限制

### 多变量一致性

两个原子变量分别正确更新，不代表它们组成的状态能被其他线程作为一致快照观察。如果多个字段必须共同保持不变量，通常需要互斥量、版本号、单一原子状态编码或经过证明的并发协议。

### ABA

CAS 只比较当前值是否等于 `expected`。如果值经历了 `A → B → A`，CAS 可能无法发现中间变化。递增版本号、标记指针或其他防 ABA 方案只能解决值复用问题，仍不能自动解决对象生命周期。

### 对象生命周期与内存回收

原子指针只保护指针值的访问，不会延长裸指针所指对象的生命周期。在线程读取指针和使用对象之间，其他线程可能删除或复用对象，造成悬空访问和未定义行为。完整无锁容器必须把状态发布、所有权和内存回收作为同一个协议设计。
