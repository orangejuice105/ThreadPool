# ThreadPool

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20WSL-lightgrey.svg)
![CMake](https://img.shields.io/badge/CMake-thread__pool-green.svg)
![Dependencies](https://img.shields.io/badge/Deps-Zero%20External-orange.svg)

**ThreadPool** 是一个约 160 行纯 C++17 标准库实现的**固定线程数线程池库**。调用方通过 `enqueue()` 提交任意可调用对象与参数并获取 `std::future`，原生支持 move-only 参数、引用语义与跨线程异常传递，可通过 CMake 目标 `thread_pool` 直接链接集成。

---

## 特性

- **零外部依赖、直接嵌入**：仅依赖 C++17 标准库与系统线程库，模板入口集中在 `include/thread_pool.h`，生命周期逻辑位于 `src/thread_pool.cpp`，通过 CMake 库目标 `thread_pool` 暴露。
- **任意签名与精确返回推导**：`enqueue(F&&, Args&&...)` 接受普通函数、Lambda 与函数对象，自动推导并返回 `std::future<ReturnType>`（含 `std::future<void>` 与引用返回 `std::future<T&>`）。
- **Move-only 参数与引用传递**：支持按移动语义转移 `std::unique_ptr` 等不可拷贝参数，并支持通过 `std::ref()` / `std::cref()` 显式传递外部变量引用。
- **跨线程异常隔离与传播**：用户任务抛出的异常由 `std::packaged_task` 捕获并在调用 `future.get()` 时重新抛出，工作线程不受影响继续消费后续任务。
- **构造异常安全与析构优雅排空**：线程创建中途失败时自动回滚并回收已启动线程；正常析构保证所有已入队任务执行完成后再退出。

---

## 快速开始

### 环境要求
- 支持 C++17 的编译器（如 `g++ >= 11`），CMake >= 3.13，系统线程库（已在 Linux / WSL 环境验证构建）

### 编译并运行内置示例
```bash
git clone https://github.com/orangejuice105/ThreadPool.git
cd ThreadPool

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/main
```

`src/main.cpp` 覆盖 `std::ref` 引用修改、无返回值任务、`int` / `std::string` 返回值、`std::unique_ptr` 移动参数、异常捕获与多任务并发结果回收。

### CMake 集成与最小调用示例
引入本仓库后直接链接 `thread_pool` 目标（自动传递头文件路径与 `Threads::Threads` 依赖）：

```cmake
add_subdirectory(ThreadPool)
target_link_libraries(your_app PRIVATE thread_pool)
```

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

## 核心设计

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

1. **参数打包与返回类型推导**：`enqueue()` 通过 `std::make_tuple(std::forward<Args>(args)...)` 保存参数并在 `mutable` Lambda 中以 `std::apply(func, std::move(args_tuple))` 解包执行，结合 `-> decltype(auto)` 与 `std::invoke_result_t<decltype(boundTask)&>` 保留引用返回与 move-only 参数语义；普通左值默认按副本保存并以右值传参，需引用原对象时显式传入 `std::ref()` / `std::cref()`。
2. **`shared_ptr<packaged_task>` 桥接类型擦除队列**：`std::queue<std::function<void()>>` 要求队列元素可拷贝，而 `std::packaged_task` 仅支持移动；通过 `std::shared_ptr` 托管 `packaged_task` 并在入队 Lambda 中按值捕获，在不引入自定义 move-only 包装器的前提下完成类型擦除与异常传播。
3. **锁外通知与锁外执行**：提交端在锁内仅检查 `stop` 并入队，解锁后调用 `condition.notify_one()`；工作线程使用带谓词的 `condition.wait(lock, !tasks.empty() || stop)` 消除虚假唤醒，取出队首后立即释放互斥锁再执行任务，避免耗时任务阻塞队列操作。
4. **构造失败回滚防 `std::terminate()`**：构造前先校验 `numThreads > 0`（否则抛 `std::invalid_argument`）并 `threads.reserve()`；若创建第 k 个线程抛异常，捕获后置 `stop = true`、`notify_all()` 并逐个 `join()` 已建线程再重抛，避免销毁仍处于 `joinable()` 状态的 `std::thread`。

---

## 并发契约与限制

### 使用契约
- **生命周期与销毁**：`ThreadPool` 不可拷贝、不可移动；销毁前所有外部提交线程必须停止调用 `enqueue()`，且不得在线程池自身的工作线程内析构（否则会自 `join()`）。
- **引用与共享状态**：`std::ref()`、裸指针或 Lambda 引用捕获不延长原对象生命期，被引用对象（含返回引用所指对象）须存活至任务结束；并发访问共享数据由调用方自行同步。
- **防池内递归死锁**：工作线程向同一线程池提交任务并立即 `future.get()` 等待可能耗尽可用线程导致死锁（单线程时必然死锁）。
- **完成顺序**：任务按 FIFO 顺序出队，但多线程并行执行下完成顺序不保证与提交顺序一致。

### 已知限制
- **无界队列与固定规模**：任务队列未设容量上限（生产持续快于消费会增长内存），且不支持运行时动态扩缩容。
- **有限控制面**：暂不提供任务取消、优先级调度、超时批量等待或独立于析构的显式 `shutdown()` 接口；析构会等待在途及已入队任务全部返回。
- **可调用对象限制**：保存的函数对象以左值形式调用，不支持仅提供右值限定 `operator()() &&` 的可调用类型。
- **验证范围**：当前以 `src/main.cpp` 验证主要功能路径，尚未配备独立自动化单元测试、Sanitizers 回归与性能微基准。
