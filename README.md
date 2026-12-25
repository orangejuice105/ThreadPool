# ThreadPool

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20WSL-lightgrey.svg)
![CMake](https://img.shields.io/badge/CMake-thread__pool-green.svg)
![Dependencies](https://img.shields.io/badge/Deps-Zero%20External-orange.svg)

**ThreadPool** 是一个约 160 行纯 C++17 标准库实现的**固定线程数线程池库**。调用方通过 `enqueue()` 提交任意可调用对象与参数并获取 `std::future`，原生支持 move-only 参数、引用语义与跨线程异常传递，可通过 CMake 目标 `thread_pool` 直接链接集成。

---

## 为什么做 ThreadPool

在 C++ 服务或工具中处理并发短任务时，常见方案通常面临两类取舍：

- **按任务临时创建 `std::thread`**：频繁创建和回收内核线程开销高，并发度难以受控，且返回值与异常回传需要大量样板代码。
- **引入重型并发框架**：功能庞大但会带来外部构建依赖，对只需要简洁固定 worker 池与 `std::future` 接口的轻量模块显得过重。

**ThreadPool** 仅依赖 C++17 标准库与系统线程库，聚焦三个工程目标：

1. **轻量易集成**：模板入口保留在单头文件 `include/thread_pool.h`，生命周期逻辑收敛在 `src/thread_pool.cpp`，通过标准 CMake 库目标 `thread_pool` 暴露。
2. **完整的现代 C++ 调用语义**：精确转发任意参数与返回类型，原生支持 `std::unique_ptr` 等不可拷贝参数、返回引用以及任务异常向调用方透明传递。
3. **构造异常安全与确定性排空**：线程创建中途失败时自动回滚已启动线程；正常析构时保证已入队任务全部执行完毕后再回收工作线程。

---

## 核心能力

- **通用异步任务提交**：`enqueue(F&&, Args&&...)` 接受普通函数、Lambda 与函数对象，自动推导返回类型并返回 `std::future<ReturnType>`（含 `std::future<void>` 与 `std::future<T&>`）。
- **Move-only 参数与引用传递**：支持按移动语义转移 `std::unique_ptr` 等独占资源，并支持通过 `std::ref()` / `std::cref()` 安全传递外部变量引用。
- **跨线程异常隔离与传播**：用户任务抛出的异常由 `std::packaged_task` 捕获并在调用 `future.get()` 时重新抛出，工作线程不受影响继续处理后续任务。
- **端到端示例验证**：`src/main.cpp` 覆盖 `std::ref` 引用修改、无返回值任务、`int` / `std::string` 返回值、`std::unique_ptr` 移动参数、异常捕获与多任务并发回收，已在 Linux / WSL 环境通过编译与运行验证（当前仓库尚未包含独立自动化单元测试或微基准套件）。

---

## 核心架构与关键设计

```mermaid
flowchart LR
    C["Caller Threads (enqueue)"]
    W["Lambda Bind + std::apply (decltype(auto))"]
    PT["shared_ptr of packaged_task"]
    Q["FIFO Queue (Mutex + CV + stop)"]
    WK["Fixed Worker Threads (Pop under Lock, Run Unlocked)"]
    F["std::future to Caller (Result / Exception)"]

    C --> W --> PT --> Q --> WK
    PT -.->|"get_future()"| F
    WK -.->|"Set Value / Exception"| F
```

### 1. 参数打包与返回类型精确推导
- **问题**：普通 Lambda 难以直接转发参数包，且默认返回推导会剥离引用类型；直接值捕获又无法承载 `std::unique_ptr` 等不可拷贝参数。
- **方案**：`enqueue()` 通过 `std::make_tuple(std::forward<Args>(args)...)` 打包参数并在 `mutable` Lambda 中使用 `std::apply(func, std::move(args_tuple))` 解包执行，配合 `-> decltype(auto)` 与 `std::invoke_result_t<decltype(boundTask)&>` 推导真实返回类型。
- **收益**：既支持 move-only 参数与 `std::future<T&>` 引用返回，又保持调用接口简洁；普通左值默认按副本保存并以右值传参，需要修改原对象时显式使用 `std::ref()` / `std::cref()` 即可。

### 2. `shared_ptr<packaged_task>` 桥接类型擦除队列与异常传播
- **问题**：任务队列使用 `std::queue<std::function<void()>>` 统一擦除任务类型，但 `std::function` 要求可调用对象可拷贝，而 `std::packaged_task` 仅支持移动。
- **方案**：将 `std::packaged_task<ReturnType()>` 托管在 `std::shared_ptr` 中，再由入队 Lambda 按值捕获该智能指针并调用 `(*task)()`。
- **收益**：在不手写自定义 move-only 函数包装器的前提下完成类型擦除，并复用标准库 `packaged_task` 实现返回值与异常向 `std::future` 的无损传递。

### 3. 临界区最小化与防虚假唤醒
- **方案**：提交端在互斥锁内仅检查 `stop` 状态并入队，离开锁作用域后再调用 `condition.notify_one()`；工作线程使用带谓词的 `condition.wait(lock, !tasks.empty() || stop)` 消除虚假唤醒，取出队首任务后立即 `lock.unlock()` 再执行用户代码。
- **收益**：耗时任务不会阻塞其他线程提交或领取任务，且 `stop` 与队列共享同一把互斥锁，状态切换与唤醒具备严格可见性保证。

### 4. 构造失败回滚与优雅排空析构
- **问题**：构造函数创建第 k 个线程失败（如系统资源不足）时，若直接让异常离开构造函数，已创建的 `std::thread` 仍处于 `joinable()` 状态，销毁时会直接触发 `std::terminate()`。
- **方案**：构造前先校验 `numThreads > 0`（否则抛 `std::invalid_argument`）并 `threads.reserve()`；创建循环包裹在 `try / catch (...)` 中，任一线程创建失败即置 `stop = true`、`notify_all()` 并逐个 `join()` 已建线程后再重抛原异常。正常析构时同样通知所有工作线程，并在 `stop && tasks.empty()` 条件满足后退出。
- **收益**：杜绝构造异常导致的进程异常终止，并保证正常析构期间已入队任务全部执行完成。

---

## 快速开始

### 环境要求
- 支持 C++17 的编译器（如 `g++ >= 11`），CMake >= 3.13，系统线程库（已在 Linux / WSL 环境验证构建）

### 编译并运行示例
```bash
git clone https://github.com/orangejuice105/ThreadPool.git
cd ThreadPool

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/main
```

### 最小集成示例
在 CMake 工程中引入本仓库后，直接链接 `thread_pool` 目标（自动传递头文件路径与 `Threads::Threads` 依赖）：

```cmake
add_subdirectory(ThreadPool)
target_link_libraries(your_app PRIVATE thread_pool)
```

最小调用代码（覆盖返回值、move-only 参数、`std::ref` 与异常捕获）：

```cpp
#include "thread_pool.h"
#include <functional>
#include <iostream>
#include <memory>
#include <stdexcept>

int main() {
    ThreadPool pool(4);

    int counter = 1;
    auto f1 = pool.enqueue([](int& n) { return ++n; }, std::ref(counter));
    auto f2 = pool.enqueue([](std::unique_ptr<int> p) { return *p * 2; },
                           std::make_unique<int>(21));
    auto f3 = pool.enqueue([]() -> int { throw std::runtime_error("task error"); });

    std::cout << f1.get() << ", " << f2.get() << '\n'; // 2, 42
    try {
        f3.get();
    } catch (const std::exception& e) {
        std::cout << e.what() << '\n'; // task error
    }
    return 0;
}
```

---

## 并发契约与使用注意

- **对象生命周期**：`ThreadPool` 不可拷贝、不可移动；销毁前必须确保所有外部提交线程已停止调用 `enqueue()`，且不得在线程池自身的工作线程内销毁该对象（否则会自 `join()`）。
- **引用与共享数据安全**：`std::ref()`、裸指针或 Lambda 引用捕获不会延长对象生命期，被引用对象（含返回引用所指对象）必须存活至任务完成；多个任务并发访问共享状态需由调用方自行同步。
- **避免池内递归等待死锁**：工作线程如果向同一线程池提交新任务并立即调用 `future.get()` 阻塞等待，可能耗尽全部工作线程导致死锁（线程数为 1 时必然死锁）。
- **执行顺序**：任务按 FIFO 顺序出队，但多个工作线程并行执行，任务完成顺序不保证与提交顺序一致。

---

## 当前边界与非目标

为了保持实现紧凑与依赖最小化，当前版本刻意限定了以下边界：

- **无界队列与固定规模**：任务队列未设容量上限（生产持续快于消费会增长内存），且不支持运行时动态扩缩容。
- **有限控制面**：暂未提供任务取消、优先级调度、超时批量等待或独立于析构的显式 `shutdown()` 接口；析构会一直等待在途及已入队任务返回。
- **可调用对象限制**：保存的函数对象以左值形式调用，不支持仅提供右值限定 `operator()() &&` 的可调用类型。
- **测试与基准边界**：目前通过 `src/main.cpp` 验证主要功能路径，尚未配备独立的自动化单元测试套件、Sanitizers 回归与吞吐延迟微基准。
