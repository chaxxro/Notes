# 从 SFINAE 到 Concept

C++ 泛型编程经常需要表达一个问题：

> 某个模板只应该对满足特定条件的类型可用。

C++17 及更早版本通常通过 SFINAE、类型萃取和 `std::enable_if` 间接表达这种约束；C++20 引入 Concept 和 `requires`，可以直接声明模板参数必须满足的条件

这条演进路线可以概括为：

```text
SFINAE：替换失败时移除模板候选
    ↓
std::enable_if / 检测惯用法：主动制造或利用替换失败
    ↓
if constexpr：模板选中后，在函数体中选择实例化的分支
    ↓
Concept + requires：直接声明和组合模板约束
```

需要注意：`if constexpr` 与另外三者解决的问题不在同一层。SFINAE、`enable_if` 和约束主要决定模板是否可用；`if constexpr` 决定模板已经被选中后，函数体中的哪个分支被实例化

## SFINAE

SFINAE 是 Substitution Failure Is Not An Error 的缩写，意思是“替换失败不是错误”

它是 C++ 模板参数替换阶段的一条语言规则：编译器将推导或显式给出的模板实参代入模板声明时，如果立即上下文中的某个依赖类型或表达式无效，该失败不会立刻让整个程序报错，而是使当前函数模板特化从候选集中移除，或者使当前类模板偏特化不可用

### 替换失败与硬错误

SFINAE 只处理模板参数替换期间、立即上下文中的特定失败。函数类型、模板参数列表、返回类型等声明部分通常属于立即上下文；由函数体实例化或其他副作用引发的错误通常是硬错误

```cpp
#include <cstddef>

// value.size() 出现在返回类型中，属于立即上下文。
template <typename T>
auto get_size(const T& value) -> decltype(value.size()) {
  return value.size();
}

// 兜底重载。
std::size_t get_size(...) {
  return 0;
}

// 错误出现在函数体中，不属于 SFINAE。
template <typename T>
void call_size(const T& value) {
  value.size();
}

int main() {
  get_size(42);   // 模板替换失败，选择 get_size(...)
  // call_size(42); // 选中模板后实例化函数体，产生硬错误
}
```

对于 `get_size(42)`：

```text
T 推导为 int
→ 将 int 代入 decltype(value.size())
→ int 没有 size()，返回类型替换失败
→ 函数模板候选被移除
→ 兜底重载 get_size(...) 被选中
```

而 `call_size(42)` 在重载决议时声明本身有效，因此函数模板会被选中。之后实例化函数体时才发现 `int` 没有 `size()`，这已经不是 SFINAE 阶段，因此是硬错误

### SFINAE 不是“忽略所有模板错误”

需要同时满足以下条件，失败才可能按照 SFINAE 处理：

1. 当前正在进行模板参数替换
2. 失败来自依赖模板参数的类型或表达式
3. 失败发生在模板声明的立即上下文中

因此，SFINAE 的含义不是“模板出错也没关系”，而是：

> 某个模板特化在替换阶段无法形成合法声明时，不让它参与后续选择。

如果所有候选都因替换失败或其他原因不可行，最终仍会报告 `no matching function`

## SFINAE 在重载选择中的位置

以下示例使用 `std::enable_if` 构造两个互斥的函数模板：

```cpp
#include <iostream>
#include <string>
#include <type_traits>

// 仅对整数类型启用。
template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void process(T value) {
  std::cout << "integral: " << value << '\n';
}

// 仅对浮点类型启用。
template <typename T,
          std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
void process(T value) {
  std::cout << "floating: " << value << '\n';
}

// 普通函数。
void process(const std::string& value) {
  std::cout << "string: " << value << '\n';
}

int main() {
  process(42);
  process(3.14);
  process(std::string("hello"));
}
```

以 `process(42)` 为例，可以用下面的简化流程理解：

### 第一步：名称查找

编译器找到所有名为 `process` 的声明：两个函数模板和一个普通函数。这些声明形成初始候选集合。

### 第二步：模板参数推导与替换

编译器针对两个函数模板根据实参 `42` 推导出 `T = int`，然后把 `int` 代入模板声明：

- 整数版本：`std::enable_if_t<true, int>` 得到 `int`，替换成功
- 浮点版本：`std::enable_if_t<false, int>` 对应的 `type` 不存在，替换失败；通过 SFINAE 移除该模板候选

### 第三步：检查可行函数

编译器检查剩余候选的函数参数能否接受当前实参：

- 整数模板版本能够精确接受 `int`
- `process(const std::string&)` 无法接受 `int`，不是可行函数

这里普通函数不是因为 SFINAE 被移除，而是因为实参转换不成立而不可行

### 第四步：选择最佳可行函数

可行函数集合中只剩整数模板版本，因此它被选中。如果存在多个可行函数，编译器会按照标准的重载决议、模板偏序和约束偏序等规则选择最佳函数

### 第五步：实例化函数体

编译器实例化被选中的 `process<int>` 函数体。此时函数体内出现的无效代码通常会导致硬错误

```mermaid
flowchart TD
    A["调用 process(42)"] --> B["名称查找：收集同名声明"]
    B --> C["模板参数推导：T = int"]
    C --> D1["整数模板：替换成功"]
    C --> D2["浮点模板：替换失败"]
    D2 --> E2["SFINAE：移除模板候选"]
    D1 --> F["检查可行函数与实参转换"]
    B --> D3["普通函数：无法接受 int"]
    D3 --> F
    F --> G["选择整数模板"]
    G --> H["实例化 process<int> 函数体"]
```

关键点：

- SFINAE 发生在模板替换阶段
- 普通函数参数不匹配不属于 SFINAE，而属于可行函数检查
- SFINAE 只负责让某个模板候选不可用，不负责保证一定存在最终匹配
- 函数体通常在模板被选中之后实例化，其中的错误不是 SFINAE

## `std::enable_if` 的角色

`std::enable_if` 利用“条件为假时没有成员类型 `type`”这一结构，主动让模板声明在条件不满足时替换失败

```cpp
// 简化后的主模板：条件为 false 时没有 type。
template <bool B, typename T = void>
struct enable_if {};

// 条件为 true 时提供 type。
template <typename T>
struct enable_if<true, T> {
  using type = T;
};
```

`std::enable_if` 是标准库工具，SFINAE 是语言规则`enable_if<false>` 也不是在任何地方都能触发 SFINAE：只有不存在的 `type` 出现在模板替换的立即上下文中时，才可能使当前模板候选或偏特化不可用

关于 `enable_if` 的常见放置位置、默认类型模板参数、默认非类型模板参数、类模板偏特化和常见陷阱，参见：[enable_if](../Cpp标准库/enable_if.md)

## `if constexpr`：在函数体中选择实现

`if constexpr` 由 C++17 引入。它的条件在编译期求值；模板实例化时，不满足条件的分支成为 discarded statement，通常不会被实例化

```cpp
#include <iostream>
#include <string>
#include <type_traits>

template <typename T>
void print_value(T&& value) {
  using U = std::decay_t<T>;

  if constexpr (std::is_same_v<U, std::string> ||
                std::is_same_v<U, const char*> ||
                std::is_same_v<U, char*>) {
    std::string text = value;
    std::cout << "string: " << text << '\n';
  } else if constexpr (std::is_arithmetic_v<U>) {
    std::cout << "number: " << value << '\n';
  } else {
    std::cout << "other type\n";
  }
}

int main() {
  print_value("abc");
  print_value(42);
  print_value(1.5);
}
```

这里无论传入什么类型，`print_value` 都是可用候选；`if constexpr` 只是在选中并实例化 `print_value<T>` 后决定保留哪个函数体分支

| 问题 | SFINAE / Concept | `if constexpr` |
|---|---|---|
| 发生位置 | 模板接口和候选选择阶段 | 模板函数体实例化阶段 |
| 主要作用 | 决定模板是否可用 | 决定采用哪个实现分支 |
| 条件不满足 | 候选不可用或偏特化不可用 | 丢弃当前分支，继续实例化其他分支 |
| 是否能改变重载集合 | 能 | 不能 |

因此，`if constexpr` 不是 SFINAE 或 Concept 的直接替代品。它适合在同一个泛型接口内部根据类型性质选择实现；如果某种类型根本不应该看到这个接口，则应该使用约束

## Concept 与约束

C++20 引入 Concept，用来命名和组合模板约束。Concept 的定义形式是：

```cpp
template <模板参数列表>
concept 概念名 = 布尔约束表达式;
```

例如：

```cpp
#include <concepts>

template <typename T>
concept Integral = std::integral<T>;
```

Concept 本身不是一个类型或函数，而是一个在模板实参下求值为 `true` 或 `false` 的命名约束

### 使用 Concept 约束模板

同一个 Concept 可以通过多种语法放到模板接口上。以下写法分别展示语法，不应在同一作用域中同时定义为同名函数：

```cpp
// 形式一：requires 子句位于模板声明之后、函数声明之前。
template <typename T>
requires Integral<T>
void process_prefix(T value) {
}
```

```cpp
// 形式二：尾置 requires 子句。
template <typename T>
void process_suffix(T value) requires Integral<T> {
}
```

```cpp
// 形式三：约束模板参数。
template <Integral T>
void process_constrained(T value) {
}
```

```cpp
// 形式四：约束 abbreviated function template 的 auto 参数。
void process_abbreviated(Integral auto value) {
}
```

这四种形式都在声明模板接口的约束。约束不满足时，函数不是可行候选；与 `enable_if` 相比，代码可以更直接地表达“模板要求什么”。

## `requires` 子句与 requires-expression

`requires` 有两个容易混淆但用途不同的角色。

### requires 子句：把约束附加到声明

下面的 `requires Integral<T>` 是 requires 子句：

```cpp
template <typename T>
requires Integral<T>
void process(T value) {
}
```

它回答的是：

> 这个函数模板要满足什么条件才可用？

### requires-expression：检查类型和表达式是否合法

requires-expression 会产生一个布尔结果，用来描述某些类型、成员或表达式是否存在以及是否满足附加要求：

```cpp
requires (可选的局部参数列表) {
  requirement-seq
}
```

例如，下面的 Concept 检查 `T` 是否有可调用的 `run()`，并且返回类型是否正好是 `void`：

```cpp
#include <concepts>

template <typename T>
concept Runnable = requires(T value) {
  { value.run() } -> std::same_as<void>;
};

template <Runnable T>
void execute(T& value) {
  value.run();
}
```

requires-expression 中的表达式只用于检查合法性，不会真的执行。

## requires-expression 中的四类 requirement

### 简单要求（simple requirement）

```cpp
template <typename T>
concept HasSize = requires(const T& value) {
  value.size();
};
```

`value.size();` 检查该表达式是否有效，不检查具体返回类型。

### 类型要求（type requirement）

```cpp
template <typename T>
concept HasValueType = requires {
  typename T::value_type;
};
```

它检查 `T::value_type` 这个嵌套类型是否存在。

### 复合要求（compound requirement）

```cpp
#include <concepts>
#include <cstddef>

template <typename T>
concept Sized = requires(const T& value) {
  { value.size() } -> std::convertible_to<std::size_t>;
};
```

复合要求可以检查表达式是否合法，并通过返回类型约束检查结果类型。还可以在表达式后加入 `noexcept`，要求该表达式不抛异常：

```cpp
template <typename T>
concept NothrowMemberSwappable = requires(T& left, T& right) {
  { left.swap(right) } noexcept;
};
```

### 嵌套要求（nested requirement）

```cpp
#include <type_traits>

template <typename T>
concept NothrowMovable = requires {
  requires std::is_nothrow_move_constructible_v<T>;
};
```

嵌套要求通过第二个 `requires` 检查另一个约束表达式是否为 `true`。

四种 requirement 可以组合到一个 Concept 中：

```cpp
#include <concepts>
#include <cstddef>

template <typename T>
concept ContainerLike = requires(T container, const T const_container) {
  typename T::value_type;                              // 类型要求
  container.begin();                                   // 简单要求
  container.end();                                     // 简单要求
  { const_container.size() } ->
      std::convertible_to<std::size_t>;                 // 复合要求
  requires std::default_initializable<
      typename T::value_type>;                          // 嵌套要求
};
```

## 从类型判断到行为约束

`std::enable_if` 经常与 `std::is_same`、`std::is_integral` 等类型萃取组合，根据“类型是什么”控制模板。Concept 既可以复用这些布尔条件，也可以通过 requires-expression 描述“类型能够做什么”。

### 根据类型身份定义字符串约束

```cpp
#include <string>
#include <type_traits>

template <typename T>
concept StringLike =
    std::is_same_v<std::decay_t<T>, std::string> ||
    std::is_same_v<std::decay_t<T>, const char*> ||
    std::is_same_v<std::decay_t<T>, char*>;
```

这里使用 `std::decay_t`，因此 `const char[N]` 字符数组能够退化成 `const char*`。

### 根据可执行操作定义字符串约束

如果真正需要的是“能够构造 `std::string`”，可以直接检查这个行为：

```cpp
#include <concepts>
#include <string>
#include <utility>

template <typename T>
concept StringConstructible = requires(T&& value) {
  { std::string(std::forward<T>(value)) } ->
      std::same_as<std::string>;
};

template <StringConstructible T>
void print_string(T&& value) {
  std::string text(std::forward<T>(value));
}
```

行为约束通常比手工枚举 `std::string`、`const char*`、`char*` 更贴近接口真正需要的能力，但也可能接受更广泛的类型。应该根据接口语义选择“身份约束”还是“行为约束”。

## 约束组合与重载优先级

Concept 可以通过 `&&`、`||` 和 `!` 组合。定义存在包含关系的约束时，最好复用较基础的 Concept：

```cpp
template <typename T>
concept HasX = requires(T value) {
  value.x;
};

template <typename T>
concept HasXY = HasX<T> && requires(T value) {
  value.y;
};

void inspect(HasX auto value) {
  // 适用于只有 x 或至少有 x 的类型。
}

void inspect(HasXY auto value) {
  // 对同时具有 x 和 y 的类型更受约束。
}
```

对于同时满足 `HasX` 和 `HasXY` 的类型，`HasXY` 版本通常会通过约束偏序被认为更受约束，因此优先选择。

不要把 `HasXY` 完全独立地重新写成：

```cpp
template <typename T>
concept HasXYIndependent = requires(T value) {
  value.x;
  value.y;
};
```

虽然它在逻辑上蕴含 `HasX`，但编译器的约束归一化和原子约束比较不是一般意义上的逻辑定理证明。独立重复书写 `value.x` 不一定与 `HasX<T>` 形成可识别的包含关系，相应重载可能产生二义性。复用 `HasX<T>` 可以明确建立约束结构。

## 同一个约束的三种表达

假设 `process` 只接受整数类型。

### C++17：`std::enable_if`

```cpp
#include <type_traits>

template <typename T,
          std::enable_if_t<std::is_integral_v<T>, int> = 0>
void process(T value) {
}
```

这里通过让模板参数类型在条件为假时不存在，间接移除候选。

### C++20：直接使用 requires 子句

```cpp
#include <type_traits>

template <typename T>
requires std::is_integral_v<T>
void process(T value) {
}
```

这里直接声明布尔约束，不再主动制造类型替换失败。

### C++20：使用命名 Concept

```cpp
#include <concepts>

template <std::integral T>
void process(T value) {
}
```

当约束会被多处复用，或者需要组合、表达层次关系时，命名 Concept 通常最清晰。

## SFINAE、`if constexpr` 与 Concept 的关系

| 技术 | 主要阶段 | 解决的问题 | 典型用法 |
|---|---|---|---|
| SFINAE | 模板参数替换 | 替换失败时不让候选参与后续选择 | 检测类型或表达式是否有效 |
| `std::enable_if` | 模板声明 | 利用 SFINAE 条件性地启用模板 | C++11/14/17 中限制重载或偏特化 |
| `if constexpr` | 函数体实例化 | 在同一模板实现中选择有效分支 | 根据类型性质选择实现逻辑 |
| Concept / `requires` | 约束检查与重载选择 | 直接声明、组合和排序模板约束 | C++20 泛型接口 |

Concept 替代了许多过去依赖 `enable_if` 和检测惯用法的接口约束写法，但并没有让 SFINAE 这条语言规则消失。阅读旧代码、理解模板推导失败以及维护 C++17 代码时，仍然需要掌握 SFINAE。

## 常见误区

### 把函数体错误当作 SFINAE

函数体通常在候选被选中后实例化。要通过 SFINAE 检测某个操作，应把依赖表达式放入模板声明的立即上下文；在 C++20 中则优先使用 requires-expression。

### 把 `if constexpr` 当成接口约束

`if constexpr` 不会让函数模板从候选集中消失。即使某个类型最终进入兜底分支，该接口仍然对它可见。

### 混淆 requires 子句与 requires-expression

- `requires Constraint<T>` 是附加到模板声明上的 requires 子句。
- `requires(T value) { value.run(); }` 是产生布尔约束结果的 requires-expression。

### 用 `std::convertible_to<void>` 检查返回 `void`

如果要求成员函数返回类型必须正好是 `void`，应使用：

```cpp
{ value.run() } -> std::same_as<void>;
```

`std::same_as<void>` 比 `std::convertible_to<void>` 更准确地表达“返回类型就是 `void`”。

### 独立重复约束表达式并不自动建立包含关系

编译器不会进行一般性的逻辑推理。需要让一个 Concept 明确包含另一个 Concept，才能更可靠地参与约束偏序。
