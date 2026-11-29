# Python 异步编程学习笔记

查询 A 要等2秒，查询 B 要等3秒。逐个查询，大约要5秒；让两段等待重叠，大约只需3秒。

**异步编程就是利用等待时间：一个任务在等结果时，先推进其他任务，结果准备好后再回来继续。**

下面用四组小程序，依次弄清：协程怎样执行、任务怎样交替、什么会阻塞线程、结果怎样传回来。

## 目录

- [先认识几个名字](#concepts)
- [第一组：调用以后，什么时候执行](#exercise-1)
- [第二组：怎样让任务并发](#exercise-2)
- [第三组：阻塞线程是什么意思](#exercise-3)
- [第四组：Future 怎样传递结果](#exercise-4)
- [常用写法速查](#reference)
- [学习参考](#sources)

示例使用 Python 标准库，执行顺序按 Python 3.13 默认 Task 调度方式说明。

展开完整代码，保存为对应的 `.py` 文件，再在文件所在目录运行，例如：

```bash
python exercise_01.py
```

<a id="concepts"></a>

## 先认识几个名字

| 名字 | 先这样理解 |
|---|---|
| 协程对象 | 一次可以暂停、恢复的函数执行 |
| Task（任务） | 负责推进协程执行，记录它是否完成、返回了什么 |
| 事件循环 | 安排哪个 Task 现在获得执行机会 |
| Future | 保存一个稍后才准备好的结果，以及完成状态 |

`async def` 定义协程函数，调用后得到协程对象。`asyncio` 是提供异步工具的模块；`time` 是提供时间操作的模块。

进程包含线程，线程运行事件循环，事件循环调度 Task，Task 推进协程。标准 asyncio 用法中，一个线程同一时刻只能运行一个事件循环；同一线程可以先后运行不同的循环，不同线程也可以各自运行事件循环。当前四组练习使用一个线程、一个事件循环来调度多个 Task，当前 Task 真正暂停或结束后，事件循环再推进其他可运行的 Task。

<a id="exercise-1"></a>

## 第一组：调用以后，什么时候执行

先看两行，放在 `async def main()` 内执行：

```python
coro = add_one(5)
result = await coro
```

第一行创建协程对象，保存到 `coro`。第二行进入 `add_one` 的函数体，等它返回，再把返回值保存到 `result`。

**`coro` 是执行过程的对象，`result` 是这次计算得到的数字。**

<details>
<summary>展开完整代码：exercise_01.py</summary>

```python
import asyncio
import time


async def add_one(number):
    print("add_one 函数体开始执行")
    result = number + 1
    time.sleep(1)  # 阻塞当前线程1秒
    print("add_one 函数体执行结束")
    return result


async def main():
    print("main 开始执行")

    coro = add_one(5)
    print("已经创建协程对象")
    print("coro 的类型：", type(coro))

    print("准备执行 await")
    result = await coro

    print("你好！")
    print("获得返回值：", result)
    print("main 执行结束")


if __name__ == "__main__":
    asyncio.run(main())
```

</details>

这段程序按下面的顺序执行：

```text
创建 coro → 打印对象类型 → await coro
                              ↓
                  进入 add_one，计算并等待
                              ↓
                         return 6
                              ↓
                  回到 main，打印“你好！”
```

“你好”在 `await coro` 后面，要等它完成才能打印。即使还有其他 Task，这一句也要按当前流程等待。

这里 `main` 和 `add_one` 都是协程函数，对应的两个协程对象在同一个 Task 中执行：

```text
同一个 Task：main → add_one → main
```

文件末尾的 `asyncio.run(main())` 负责运行入口协程，管理事件循环并在结束后收尾。

<a id="exercise-2"></a>

## 第二组：怎样让任务并发

### 创建 Task，提前安排工作

```python
task = asyncio.create_task(add_one(5))
print("你好！")
result = await task
```

`create_task` 把协程安排成独立任务。当前 main 会继续打印“你好”；到 `await task` 时，如果任务还没完成，main 才暂停，事件循环便有机会推进它。

> [!IMPORTANT]
> **创建 Task 是安排执行；获得调度后，Task 才真正运行。**

如果在打印前加入 `await asyncio.sleep(0.5)`，main 会提前暂停，另一个 Task 就能先开始执行：

```text
main：     安排任务 → 暂停0.5秒 → 打印“你好” → 等结果
add_one：            开始 → 暂停2秒 ─────────→ 返回6
```

<details>
<summary>展开完整代码：exercise_02.py</summary>

```python
import asyncio
import time


async def add_one(number):
    print(f"add_one({number}) 开始执行")
    await asyncio.sleep(2)
    print(f"add_one({number}) 执行结束")
    return number + 1


async def main():
    print("main 开始执行")
    start = time.perf_counter()

    task = asyncio.create_task(add_one(5))
    print("已经创建 add_one 的 Task")

    await asyncio.sleep(0.5)
    print("你好！")

    result = await task
    print("获得返回值：", result)
    print(f"总耗时：{time.perf_counter() - start:.2f} 秒")


if __name__ == "__main__":
    asyncio.run(main())
```

</details>

> [!TIP]
> 注释掉 `await asyncio.sleep(0.5)`，再观察“你好”与“add_one 开始执行”的先后顺序。

因此，**`await task` 可以等待一个已经开始、甚至已经完成的任务**。Task 的执行机会来自事件循环的调度。

### 为什么逐个 await 要4秒，gather 只要2秒

```python
first = await add_one(5)
second = await add_one(10)
```

第一行结束后才调用第二行。两次各等待2秒，加起来约4秒。第一段等待期间，第二次工作尚未创建和安排。

```python
results = await asyncio.gather(add_one(5), add_one(10))
```

gather 把两次工作分别安排成 Task，等待可以重叠，耗时约2秒。返回值按传入顺序排列，这里是 `[6, 11]`。

也可以先创建两个 Task，再逐个 await 它们：两次工作已被安排，等待同样能重叠。

| 写法 | 两次各等待2秒时 |
|---|---|
| 逐个 await 协程 | 约4秒 |
| 先创建两个 Task，再逐个 await | 约2秒 |
| gather 接收两个协程 | 约2秒 |

<details>
<summary>展开三种计时对照：保留 add_one 和入口，只替换 main</summary>

逐个 await：

```python
async def main():
    start = time.perf_counter()

    first = await add_one(5)
    second = await add_one(10)
    results = [first, second]

    print("返回值：", results)
    print(f"总耗时：{time.perf_counter() - start:.2f} 秒")
```

gather：

```python
async def main():
    start = time.perf_counter()

    results = await asyncio.gather(
        add_one(5),
        add_one(10)
    )

    print("返回值：", results)
    print(f"总耗时：{time.perf_counter() - start:.2f} 秒")
```

先创建两个 Task：

```python
async def main():
    start = time.perf_counter()

    task_a = asyncio.create_task(add_one(5))
    task_b = asyncio.create_task(add_one(10))

    first = await task_a
    second = await task_b

    print("返回值：", [first, second])
    print(f"总耗时：{time.perf_counter() - start:.2f} 秒")
```

</details>

<a id="exercise-3"></a>

## 第三组：阻塞线程是什么意思

**阻塞线程，就是这条线程必须在这里等操作完成，才能继续执行代码。**

例如 `time.sleep(2)` 会让当前线程休眠约2秒。事件循环也运行在这条线程里，因此这段时间它也无法推进其他 Task。

```text
线程休眠 → 事件循环也要等待 → 心跳任务暂时无法打印
```

而 `await asyncio.sleep(2)` 会暂停当前 Task，把执行权交回事件循环。线程可以继续运行事件循环，推进心跳任务。

| 操作 | 等待期间，这条线程在做什么 |
|---|---|
| `time.sleep(2)` | 暂停执行，等时间到 |
| `await asyncio.sleep(2)` | 可以运行事件循环，推进其他可运行的 Task |

阻塞的范围是当前线程；其他线程和进程仍然可以由操作系统安排运行。

<details>
<summary>展开完整代码：exercise_03.py</summary>

```python
import asyncio
import time


async def waiting_task():
    print("等待任务开始")
    await asyncio.sleep(2)
    print("等待任务结束")


async def heartbeat():
    for i in range(4):
        print(f"滴答 {i + 1}")
        await asyncio.sleep(0.5)


async def main():
    start = time.perf_counter()

    await asyncio.gather(
        waiting_task(),
        heartbeat()
    )

    elapsed = time.perf_counter() - start
    print(f"总耗时：{elapsed:.2f} 秒")


if __name__ == "__main__":
    asyncio.run(main())
```

</details>

运行时，“滴答”会在等待任务暂停期间持续打印，总耗时约2秒。

再把等待任务中的 `await asyncio.sleep(2)` 换成 `time.sleep(2)`。在这个例子的默认调度顺序下，线程先休眠2秒，随后心跳才开始，又等待约2秒，总耗时约4秒。

**`async def` 中的普通函数仍保持各自的行为。**所以 `time.sleep` 放在协程里，也会阻塞线程。

代码中的 `time.perf_counter()` 用于计时，前后相减得到耗时；`{elapsed:.2f}` 表示显示小数点后两位。`.2f` 与单独的 `.2` 不同，后者对浮点数通常表示两位有效数字。

<a id="exercise-4"></a>

## 第四组：Future 怎样传递结果

这一组只有一件事：**提供者在一秒后提供100，main 等到这个结果后打印。**

```python
loop = asyncio.get_running_loop()
future = loop.create_future()
```

第一行取得当前正在运行的事件循环，保存到变量 `loop`。第二行创建一个 Future 对象，保存到变量 `future`。

Future 刚创建时尚未完成；执行 `future.set_result(100)` 后，它保存100，状态变为完成。

<details>
<summary>展开完整代码：exercise_04.py</summary>

```python
import asyncio


async def provide_result(future):
    print("提供者开始执行")

    await asyncio.sleep(1)

    future.set_result(100)
    print("提供者已经填入结果")


async def main():
    loop = asyncio.get_running_loop()
    future = loop.create_future()

    print("等待前，Future 是否完成：", future.done())

    producer_task = asyncio.create_task(
        provide_result(future)
    )

    print("main 开始等待结果")
    result = await future

    print("main 得到结果：", result)
    print("等待后，Future 是否完成：", future.done())

    await producer_task


if __name__ == "__main__":
    asyncio.run(main())
```

</details>

### 谁执行，谁等结果

| 对象 | 负责什么 |
|---|---|
| main 的 Task | 等待 Future，取得结果 |
| 提供者 Task | 等待一秒，向 Future 填入100 |
| Future | 保存结果和完成状态 |

`provide_result(future)` 把同一个 Future 传给提供者。两边引用同一个对象，所以一边填入，一边就能等到：

```text
main：       创建 Future → 安排提供者 → await future 暂停 → 取得100
提供者 Task：                         开始 → 等一秒 → 填入100
```

传参之后，main 仍持有原来的 Future。变量 `producer_task` 则保存执行提供者的 Task。

### 为什么先打印“main 开始等待结果”

main 安排提供者后，会继续执行这句打印，再在下一行 `await future` 处真正暂停。事件循环这时才有机会推进提供者。

提供者填入100后继续打印并结束；main 随后恢复，取得100。输出顺序是：

```text
等待前，Future 是否完成： False
main 开始等待结果
提供者开始执行
提供者已经填入结果
main 得到结果： 100
等待后，Future 是否完成： True
```

### 最后的 await producer_task 有什么用

`await future` 等结果准备好，`await producer_task` 等提供者全部执行完。

这个例子中，提供者填结果、打印后就结束了，因此最后一行 await 可以立即继续。若提供者还有异步收尾工作，就可能先交出结果，稍后才结束任务。

**结果准备好与提供者任务结束，可以是两个时刻。**另外，提供者填入 Future 的100与函数自身的返回值分别存在；本例提供者函数默认返回 `None`。

<a id="reference"></a>

## 常用写法速查

| 写法 | 作用 |
|---|---|
| `asyncio.run(main())` | 运行入口协程，管理事件循环 |
| `asyncio.create_task(coro)` | 创建独立 Task 并安排执行 |
| `asyncio.gather(a(), b())` | 安排多个协程为 Task，等待并收集结果 |
| `await coro` | 在当前 Task 中推进子协程，取得返回值 |
| `await task` | 等任务完成并取得返回值；已完成时立即继续 |
| `await future` | 等结果准备好；需要等待时暂停当前 Task |
| `await asyncio.sleep(1)` | 暂停当前 Task 约1秒 |

await 已完成的对象、或直接执行完的子协程，可以立即取得结果。**看到 await 时，继续看它是否真的需要挂起等待。**

### Future 先掌握三个方法

| 方法 | 作用 |
|---|---|
| `done()` | 查看是否完成；成功、异常、取消都算完成 |
| `set_result(value)` | 填入结果，标记为完成；已完成时再次设置会报错 |
| `result()` | 立即取结果；尚未完成时抛出 `InvalidStateError` |

`result()` 现在就取；`await future` 等准备好再取。已完成的 Future 可以被重复等待。

<details>
<summary>展开 Future 的其余方法与实际使用说明</summary>

| 方法 | 作用 |
|---|---|
| `set_exception(error)` | 保存异常，标记为完成；已完成时再次设置会报错 |
| `exception()` | 读取已保存的异常；成功时返回None，未完成时报错 |
| `cancel()` | 尝试取消；成功时返回True，已经完成时返回False |
| `cancelled()` | 是否已取消 |
| `add_done_callback(func)` | 注册完成后由事件循环安排执行的回调 |
| `remove_done_callback(func)` | 移除回调，返回移除数量 |
| `get_loop()` | 取得绑定的事件循环 |

Future 保存异常时，await 或 result() 会传播异常；取消后会抛出 `CancelledError`，exception() 在已取消时也会抛出取消异常。

Task 是 Future 的子类，具有完成状态和结果管理能力，同时增加推进协程的能力；Task 的结果通常由协程的 return 或异常决定。Future 本身表示结果，设置结果的代码由其他执行流程推进。

实际应用中，Future 常由异步库在内部使用，将底层回调与上层 await 连接起来。使用者通常直接 await 库提供的协程或 Task。

异步 I/O 库通过系统的非阻塞 I/O 或异步完成机制配合事件循环。已有阻塞函数可以通过 `asyncio.to_thread` 或 `loop.run_in_executor` 交给线程执行；计算密集任务需要结合进程或原生计算库等方式处理。

工作线程需要操作 asyncio Future 时，通过 `loop.call_soon_threadsafe` 把操作安排回事件循环线程，并检查完成、取消等状态。

</details>

读代码时，先找当前执行的 Task，再看它等待什么、其他哪些任务已被安排，以及结果由谁提供。

<a id="sources"></a>

## 学习参考

- [孟宝亮：Python 异步编程课程](https://www.bilibili.com/video/BV1JsLDzAEGu/)与[课程讲义](https://laomeng.net/lesson/116280/)。
- [Python Concurrency with asyncio 配套示例](https://github.com/concurrency-in-python-with-asyncio/concurrency-in-python-with-asyncio/tree/master/chapter_02)。
- Python 3.13：[协程与任务](https://docs.python.org/zh-cn/3.13/library/asyncio-task.html)、[Future](https://docs.python.org/zh-cn/3.13/library/asyncio-future.html)、[事件循环](https://docs.python.org/zh-cn/3.13/library/asyncio-eventloop.html)。
- Python 3.13：[运行器](https://docs.python.org/zh-cn/3.13/library/asyncio-runner.html)、[并发与跨线程调度](https://docs.python.org/zh-cn/3.13/library/asyncio-dev.html#concurrency-and-multithreading)、[运行阻塞代码](https://docs.python.org/zh-cn/3.13/library/asyncio-dev.html#running-blocking-code)。
