# 技术笔记订正交接说明

## 适用范围

本文用于交接 `/Users/lijunjie/Charo/笔记/工作` 下的技术笔记复习与订正工作。

## 协作原则

- 用户正在系统复习技术笔记，目标是校正概念、代码、复杂度、边界条件、生命周期、所有权、异常传播和并发时序，并优化章节结构。
- 默认先完整阅读文档、结合实际代码推演，再给出问题清单和修改建议。
- **默认由用户修改文档。未经明确授权，不得直接编辑。** 用户明确允许修改时，只改授权范围，不顺带重构其他内容。
- 用户只要求调整结构时，只移动原有内容和调整标题层级，不改写正文。
- 用户指出分析错误后，应重新读取当前文件并按实际代码推演，不沿用旧结论。
- 逐点复习时，先完整走读并记录问题，再按用户节奏逐项处理；基础机制与优化手段分层组织。
- C++ 示例尽量用严格编译参数验证；并发与生命周期问题必要时通过运行、断言或 Sanitizer 验证。

## 已完成的主要工作

- 已系统复习模板约束、主要数据结构、最短路径、设计模式及部分 C++ 标准库内容。
- 已合并并清理旧文档：
  - `工作/Cpp标准库/线程与异步任务.md`
  - `工作/Cpp标准库/互斥量与锁管理.md`
  - `工作/Cpp标准库/可调用对象与函数包装.md`
  - `工作/Cpp标准库/通用包装类型.md`
  - `工作/Cpp标准库/类型特征与类型信息.md`
- 合并文档统一以文件名作为唯一一级标题，其余标题整体下移。
- `可调用对象与函数包装.md` 已新增“可调用对象”、`std::invoke` 和编译期判断基础；Lambda、bind、function 原章节目前主要完成分析，尚未整体订正。

## 当前进度：并发与内存模型

当前核心文件：`工作/Cpp标准库/atomic.md` 与 `工作/Cpp/内存模型和内存序.md`。

`thread` 章节已完成：

- 区分 `std::thread` 对象与执行线程；
- 新增并验证 `joinable()` 独立章节；
- 梳理 `join()`、`detach()`、线程参数 decay、`std::ref/std::cref`、异常安全与 RAII；
- 修复临时 thread、成员函数调用、引用参数、所有权移动等示例；
- 将长知识说明从代码块注释提取为 Markdown 正文；
- 订正线程 ID、`native_handle()`、`yield()` 和 Linux CPU 亲和性说明；
- 在“启动线程”中补充重载函数示例，展示 `static_cast<void (*)(int)>(print)` 和明确类型函数指针两种消歧方式；示例已通过 C++17、`-pthread`、`-Wall -Wextra -Wpedantic -Werror` 编译检查。

代码块仍可能是多个独立片段的集合，不应默认把整段视为一个可直接编译的翻译单元。

`future` 部分已开始整理：原二级标题“future 相关异步操作”已改为“共享状态与异步结果”，新增共享状态总览和独立的 `std::shared_future` 章节；`std::promise` 与 `std::packaged_task` 的区别已作为独立三级标题补充。`std::async` 继续作为并列二级章节，已系统补充基本使用、执行策略、默认策略、返回值与异常传播、参数生命周期、async 共享状态的析构等待以及与 `std::thread` 的区别，相关完整示例已通过 C++17 严格编译检查。

`工作/Cpp标准库/互斥量与锁管理.md` 已完成整体重构：订正 mutex 重入和错误解锁的未定义行为、try_lock 虚假失败及同步关系；补充 timed/shared mutex、多锁加锁；将重复章节合并为“锁管理器”，系统整理 lock_guard、unique_lock、shared_lock、scoped_lock 和锁标签；补充 call_once 异常重试与同步语义；重写 condition_variable 的谓词、虚假唤醒、丢失通知、限时等待和 notify_all_at_thread_exit。主要完整示例已通过 C++17 严格编译检查。

`工作/Cpp标准库/类型特征与类型信息.md` 已按“编译期类型特征”和“运行时类型信息”两条主线整体重构。已订正 `<type_traits>`、严格类型比较、类型变换、decay、invoke_result、typeid 动态类型、type_info 引用语义及 bad_typeid/bad_cast；移除 result_of 和固定实现输出，新增 type_index。代表性示例已通过 C++17 严格编译检查。

`工作/Cpp标准库/atomic.md` 已完成整体重构：明确原子性与线程安全边界，订正支持类型、初始化版本差异、lock-free、CAS、`atomic_flag` 和 fence 语义；补充合法内存序、原子指针、C++20 `wait/notify`、`atomic_ref`、智能指针特化，以及多变量一致性、ABA 和安全内存回收限制。C++17 代表性示例和 C++20 `wait/notify` 示例已通过 Apple Clang 16 严格编译运行；当前 Xcode libc++ 的特性宏显示不支持 `atomic_ref` 和智能指针 atomic 特化，因此这两部分未能在本机编译验证。文档已链接 `工作/Cpp/内存模型和内存序.md`。

`工作/Cpp/内存模型和内存序.md` 已按语言规则优先的主线整体重构：区分硬件直觉与 C++ 抽象机，系统整理 data race、sequenced-before、modification order、coherence、synchronizes-with、release sequence 和 happens-before；重写 relaxed、release/acquire、consume、seq_cst 与 fence，补充内存序选择方法，并建立返回 `atomic.md` 的链接。代表性完整示例均通过 Apple Clang 16、C++17、`-pthread -Wall -Wextra -Wpedantic -Werror` 编译运行；数据竞争反例仅编译未运行。

## 建议继续顺序

1. 按章节逐点复习 `工作/Cpp/内存模型和内存序.md`，重点推导 happens-before 和各示例允许的结果；
2. 完成内存模型复习后，重新验证此前暂缓的 Acq-Rel 循环队列；
3. 回看其他标准库遗留问题。

## 仍需回看的旧问题

- `工作/Cpp标准库/算法.md`：严格弱序、`binary_search`、`equal_range` 比较器、`pop_heap` 顺序及堆比较器语义。
- `工作/Cpp标准库/时间和日期.md`：已初审，尚未正式订正。
- `工作/Cpp标准库/容器.md`：仍需复核 `vector` 初始化、`list` 实现保证、保留标识符和 `priority_queue` 比较器语义。
