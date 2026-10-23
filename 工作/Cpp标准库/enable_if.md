# enable_if

`std::enable_if` 是 C++11 在 `<type_traits>` 中提供的模板元编程工具，用于根据编译期条件决定一个类型是否存在。它通常与 SFINAE 配合，用来控制函数模板或类模板偏特化是否可用

需要先区分两个概念：

- SFINAE 是 C++ 模板参数替换阶段的一条语言规则
- **`std::enable_if`** 是利用这条规则构造约束的标准库工具

`std::enable_if` 本身不会主动选择函数，它只是根据条件决定是否提供成员类型 `type`。当不存在的 `type` 出现在模板参数替换的立即上下文中时，替换失败才可能通过 SFINAE 使当前模板候选不可用

## 基本原理

`std::enable_if` 的简化实现如下：

```cpp
template <bool B, class T = void>
struct enable_if {};

template <class T>
struct enable_if<true, T> {
  using type = T;
};

template <bool B, class T = void>
using enable_if_t = typename enable_if<B, T>::type;
```

其中，`enable_if_t` 是 C++14 提供的别名模板

它的核心是一个编译期类型开关：

- `enable_if<true, T>` 匹配偏特化，存在成员类型 `type`，并且 `type` 就是 `T`
- `enable_if<false, T>` 只能使用主模板，而主模板没有定义成员类型 `type`

因此：

```cpp
std::enable_if_t<true, int>  // 得到 int
```

而 `std::enable_if_t<false, int>` 对应的 `type` 不存在

### `type` 不存在不一定触发 SFINAE

`std::enable_if_t<false, int>` 不代表任何时候都会触发 SFINAE。SFINAE 生效至少要满足以下条件：

1. 当前正在进行模板参数替换
2. 失败发生在模板声明的立即上下文中，例如模板参数列表、函数参数类型或返回类型
3. 失败的类型或表达式依赖模板参数

如果在普通代码中直接使用不存在的 `type`，不会发生候选移除，而是直接产生编译错误：

```cpp
// 不处于模板参数替换过程：硬错误
using X = std::enable_if_t<false, int>;
```

如果错误位于函数体中，也不是 SFINAE：

```cpp
#include <type_traits>

template <typename T>
void foo(T value) {
  // 函数体不是函数模板声明的立即上下文。
  using OnlyIntegral = std::enable_if_t<std::is_integral_v<T>>;
}

// foo(1.2); // 实例化函数体时发生硬错误
```

只有当失败发生在模板替换的立即上下文中时，才会移除当前模板候选：

```cpp
#include <type_traits>

template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void foo(T value) {
}

foo(1);   // T = int，替换成功
// foo(1.2); // T = double，候选被移除；没有其他候选时报告无匹配函数
```

以 `foo(1.2)` 为例：

```text
T 推导为 double
→ std::is_integral_v<double> 为 false
→ std::enable_if_t<false, int> 对应的 type 不存在
→ 模板参数列表中的替换失败
→ 当前 foo 模板候选被移除
→ 如果没有其他可行候选，最终报告 no matching function
```

因此，`enable_if` 的重点不是“条件为假就忽略错误”，而是：

> 让一个依赖模板参数的类型在条件不满足时不存在，从而在模板替换阶段使当前候选不可用。

## 常见使用位置

为了触发 SFINAE，`std::enable_if_t` 通常被放在模板声明的立即上下文中。不同写法的机制相同，只是放置位置和接口表现不同

### 放在返回类型中

```cpp
#include <iostream>
#include <type_traits>

template <typename T>
std::enable_if_t<std::is_integral_v<T>, void>
foo(T value) {
  std::cout << "integral\n";
}
```

调用 `foo(1)` 时，返回类型中的表达式展开为：

```cpp
std::enable_if_t<true, void>  // 得到 void
```

函数模板有效

调用 `foo(1.2)` 时，返回类型中的 `type` 不存在，替换失败，函数模板被移出候选集

这种写法比较直观，但有两个局限：

- 约束隐藏在返回类型中，可读性一般
- 构造函数没有返回类型，因此不能使用这种写法

### 放在模板参数列表中

放在模板参数列表中又有两种常见写法。它们都能约束函数模板，但模板参数的种类以及定义多个重载时的表现不同

#### 使用默认类型模板参数

可以增加一个带默认类型实参的类型模板参数：

```cpp
#include <iostream>
#include <type_traits>

template <typename T,
          typename = std::enable_if_t<std::is_integral_v<T>>>
void foo(T value) {
  std::cout << "integral\n";
}
```

第二个模板参数可以补写成：

```cpp
typename Enable = std::enable_if_t<std::is_integral_v<T>>
```

其中：

- `typename Enable` 是类型模板参数本身
- `= std::enable_if_t<条件>` 是它的默认类型实参

当 `T` 是整数类型时，`std::enable_if_t<true>` 得到默认类型 `void`，函数模板有效；当 `T` 不是整数类型时，默认类型实参替换失败，函数模板被移出候选集

这种写法可以约束单个函数模板，也可以用于本来就能通过函数参数类型区分的重载。但是，不能只改变默认类型实参中的条件来定义多个其他部分完全相同的函数模板：

```cpp
template <typename T,
          typename = std::enable_if_t<std::is_integral_v<T>>>
void foo(T value) {
}

template <typename T,
          typename = std::enable_if_t<std::is_floating_point_v<T>>>
void foo(T value) { // 错误：与前一个模板具有相同的模板骨架
}
```

判断两个函数模板是否等价时，默认模板实参不用于区分模板。忽略默认值后，两个声明都是：

```cpp
template <typename T, typename Enable>
void foo(T value);
```

因此，第二个定义会被视为对同一个函数模板的重复定义，而不是新的重载

#### 使用默认非类型模板参数

需要构造多个具有相同函数参数列表的条件重载时，常见做法是增加一个带默认值的非类型模板参数：

```cpp
#include <iostream>
#include <type_traits>

template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void foo(T value) {
  std::cout << "integral\n";
}
```

第二个模板参数可以拆成：

```cpp
std::enable_if_t<std::is_integral_v<T>, int> = 0
// ^ 模板参数的类型                         ^ 模板参数的默认值
```

当 `T` 是整数类型时：

```cpp
std::enable_if_t<true, int>  // 得到 int
```

模板参数列表相当于：

```cpp
template <typename T, int = 0>
void foo(T value);
```

这里真正承载约束的是非类型模板参数的类型 `std::enable_if_t<条件, int>`。`= 0` 只是提供默认值，让调用者不必显式传入这个辅助参数；它不负责区分重载，也没有运行时开销

由于两个重载的条件进入了模板参数的类型，因此可以表达互斥重载：

```cpp
#include <iostream>
#include <type_traits>

template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void foo(T value) {
  std::cout << "integral\n";
}

template <typename T,
          std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
void foo(T value) {
  std::cout << "floating point\n";
}

int main() {
  foo(1);    // 只保留整数版本
  foo(1.2);  // 只保留浮点版本
}
```

这种写法不会改变函数参数列表，并且可以用于构造函数，是 C++11/14/17 中较常见的写法

### 放在函数参数列表中

也可以增加一个带默认值的函数参数：

```cpp
#include <iostream>
#include <type_traits>

template <typename T>
void foo(
    T value,
    std::enable_if_t<std::is_integral_v<T>, int>* = nullptr) {
  std::cout << "integral\n";
}
```

当 `T` 是整数类型时，第二个参数的类型相当于 `int*`。由于它有默认值，调用者仍然可以写：

```cpp
foo(1);
```

当 `T` 不是整数类型时，第二个参数类型不存在，函数模板被移出候选集。

这种写法会在函数接口中引入一个没有业务意义的参数，可读性一般；对于操作符重载或参数数量固定的接口也不方便，因此通常不优先使用。

### 放在类模板偏特化中

函数模板可以形成重载集合，编译器会收集所有同名的函数候选，然后进行模板参数推导，淘汰不可行候选，通过重载决议选出最佳函数

类模板不能像函数模板一样重载，不能写成若干个相互独立的同名类模板，但可以通过主模板和偏特化选择不同实现。类模板使用的是一个主模板和若干全特化或偏特化类模板

`std::enable_if` 常被设置成一个额外的模板参数中，它没有业务含义，也不会存放实际数据，仅用来控制偏特化是否有效，为不同模板实参选择不同实现

下面的 `is_string` 用来识别 `std::string`、`const char*`、`char*` 以及能够退化成这些类型的字符数组：

```cpp
#include <string>
#include <type_traits>

// 主模板：默认认为 T 不是字符串类型。
template <typename T, typename Enable = void>
struct is_string : std::false_type {};

// 偏特化：仅当条件成立时有效。
template <typename T>
struct is_string<T, std::enable_if_t<
    std::is_same_v<std::decay_t<T>, std::string> ||
    std::is_same_v<std::decay_t<T>, const char*> ||
    std::is_same_v<std::decay_t<T>, char*>
>> : std::true_type {};

static_assert(is_string<std::string>::value);
static_assert(is_string<const char*>::value);
static_assert(is_string<const char[4]>::value);
static_assert(!is_string<int>::value);
```

#### 为什么需要第二个模板参数

使用者写：

```cpp
is_string<T>
```

由于主模板的第二个模板参数默认为 `void`，它实际表示：

```cpp
is_string<T, void>
```

偏特化中的第二个参数则是：

```cpp
std::enable_if_t<条件>
```

`std::enable_if_t` 的第二个类型参数也默认为 `void`。因此：

- 条件成立时，偏特化的第二个参数变成 `void`，能够与 `is_string<T, void>` 匹配
- 条件不成立时，偏特化中的类型不存在，该偏特化不可用，只能回退到主模板

第二个模板参数没有业务含义，它只是给偏特化提供了一个可以发生替换失败的位置

#### 情况一：`is_string<int>`

首先补上默认模板参数：

```cpp
is_string<int>
→ is_string<int, void>
```

编译器尝试匹配偏特化，将 `T = int` 代入条件：

```cpp
std::decay_t<int>  // int
```

`int` 与 `std::string`、`const char*`、`char*` 都不相同，因此条件为 `false`：

```cpp
std::enable_if_t<false>  // type 不存在
```

偏特化在替换时失败，无法参与匹配，最终使用主模板：

```cpp
struct is_string<int, void> : std::false_type {};
```

所以：

```cpp
is_string<int>::value  // false
```

#### 情况二：`is_string<const char[4]>`

字符串字面量 `"abc"` 的类型是 `const char[4]`。补上默认参数后：

```cpp
is_string<const char[4]>
→ is_string<const char[4], void>
```

偏特化中的 `std::decay_t` 会执行数组到指针的退化：

```cpp
std::decay_t<const char[4]>  // const char*
```

条件成立，因此：

```cpp
std::enable_if_t<true>  // void
```

偏特化实际可以看成：

```cpp
struct is_string<const char[4], void> : std::true_type {};
```

它能够匹配 `is_string<const char[4], void>`，所以：

```cpp
is_string<const char[4]>::value  // true
```

可以把整个匹配过程概括为：

```text
调用 is_string<T>
→ 第二个模板参数使用默认值 void
→ 尝试匹配偏特化
→ 条件成立：enable_if_t 得到 void，偏特化匹配成功
→ 条件不成立：enable_if_t 没有 type，偏特化不可用
→ 偏特化不可用时回退到主模板
```

## 构造函数中的使用

构造函数没有返回类型，因此通常把 `std::enable_if_t` 放在模板参数列表中。例如，只允许整数类型作为缓冲区大小：

```cpp
#include <cstddef>
#include <type_traits>

class Buffer {
public:
  template <typename Size,
            std::enable_if_t<std::is_integral_v<Size>, int> = 0>
  explicit Buffer(Size size)
      : size_(static_cast<std::size_t>(size)) {}

private:
  std::size_t size_;
};

Buffer a(1024);     // 可以使用
// Buffer b(1.5);   // 构造函数模板被移除
```

实际代码还应单独处理负数、溢出等业务条件；`enable_if` 在这里只负责限制参与重载决议的类型

## 常见陷阱

### `enable_if<false>` 不一定是 SFINAE

只有模板替换立即上下文中的失败才可能触发 SFINAE。普通代码中的无效类型，以及函数体实例化时发生的错误，都是硬错误

### 默认类型模板参数不能单独区分同构函数模板

默认类型模板参数可以约束单个函数模板，但默认模板实参不参与函数模板的等价性判断。因此，不能仅改变 `typename = std::enable_if_t<条件>` 中的条件，就把两个具有相同模板参数结构和函数参数列表的声明变成不同重载。

需要定义这种条件互斥的同构重载时，可以使用前文介绍的默认非类型模板参数写法，把条件放入模板参数的类型：

```cpp
template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void foo(T value);

template <typename T,
          std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
void foo(T value);
```

### 注意模板参数的实际推导结果

如果函数参数已经写成 `T*`，传入 `int*` 时，`T` 推导为 `int`，而不是 `int*`：

```cpp
template <typename T>
void accept(
    T* ptr,
    std::enable_if_t<std::is_pointer_v<T>>* = nullptr);

// accept(static_cast<int*>(nullptr));
// T 被推导为 int，因此 std::is_pointer_v<T> 为 false。
```

如果想判断传入的完整实参类型是否是指针，可以让模板参数直接对应完整参数类型：

```cpp
template <typename T,
          std::enable_if_t<std::is_pointer_v<T>, int> = 0>
void accept(T ptr) {
}
```

### 条件重叠可能产生二义性

`enable_if` 可以移除不满足条件的候选，但不会自动推导出约束之间的包含关系。如果两个条件同时成立，剩余重载仍可能产生二义性

```cpp
template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void foo(T value);

template <typename T,
          std::enable_if_t<std::is_signed_v<T>, int> = 0>
void foo(T value);

// foo(1); // 两个条件通常都成立，调用可能产生二义性
```

因此，使用多个 `enable_if` 重载时，应尽量保证条件互斥，或者明确设计普通重载之间的优先级

### SFINAE 不检查函数体

`enable_if` 只能控制模板声明是否有效，不能保证函数体中的所有操作都合法：

```cpp
template <typename T,
          std::enable_if_t<std::is_class_v<T>, int> = 0>
void foo(T value) {
  value.run(); // is_class_v<T> 并不能保证 T 一定有 run()
}
```

如果需要检测某个表达式是否有效，C++11/14/17 可以使用检测惯用法、`std::void_t` 等技术；C++20 更适合使用 requires-expression

## 与 C++20 `requires` 和 Concept 的对照

`std::enable_if` 通过“让类型不存在”间接表达约束。C++20 可以通过 `requires` 直接声明相同约束

```cpp
// C++17：通过替换失败移除候选。
template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void process(T value) {
}
```

```cpp
// C++20：直接声明约束。
#include <concepts>

template <typename T>
requires std::integral<T>
void process(T value) {
}
```

也可以把 Concept 直接放入模板参数列表：

```cpp
#include <concepts>

template <std::integral T>
void process(T value) {
}
```

它们的目标相似，都是限制模板的适用范围，但表达方式不同：

| 对比项 | `std::enable_if` | `requires` / Concept |
|---|---|---|
| 表达方式 | 通过类型是否存在间接约束 | 直接声明模板约束 |
| 失败结果 | 替换失败后移除候选 | 约束不满足，候选不可行 |
| 可读性 | 约束可能分散在返回类型或模板参数中 | 约束位置明确 |
| 错误信息 | 往往包含较长的模板实例化信息 | 通常能指出哪个约束不满足 |
| 约束关系 | 不会自然表达约束包含关系 | 支持约束归一化和偏序选择 |

在维护旧代码或使用 C++17 及更早标准时，需要能够读懂和编写 `enable_if`；在可以使用 C++20 的新代码中，通常优先选择 Concept 和 `requires`
