---
title: "多线程"
description: "python中的多线程基础内容"
pubDate: 2026-12-02T23:49
tags: [多线程]
---

## 引入

如果只用单线程 for 循环去一个个请求, 由于网络等待时间（IO 阻塞）, 速度会非常慢, 根本达不到题目的要求. 这时候就可以用到多线程. 

一次网络请求可以抽象为: **请求, 等待, 接收** , 相比于请求和接收, 等待的时间极长, 浪费了大量时间, 在处理大量请求的时候就会有如下情况:

```
单线程串行下:
请求A, 等待A, 接收A, 请求B, 等待B, 接收B, 请求C, 等待C, 接收C...
> 请求会被前一个等待卡住, 总耗时 = 三段等待之和

多线程下:
T1  [请求A][----等待A----][接收A]
T2          [请求B][----等待B----][接收B]
T3                  [请求C][----等待C----][接收C]

```
> 三个"等待"在时间轴上互相重叠, 总耗时 ≈ 最慢的那一路  

注意这里是**重叠**, 不是"合并". 线程并没有让等待变短, 它只是在你等 A 的时候, 让别的线程去发 B. 

还有一点要先说清楚: **变快不是多线程唯一的用处**. 它还有第二种用法, 和速度完全无关 —— 让多个请求在几乎同一瞬间到达, 用来打条件竞争. 这个后面说

___

## python库

完成**多线程**相关功能需要引入 `concurrent.futures` 库, 这是官方自带的标准库, 不用 pip install 下载

```python
from concurrent.futures import ThreadPoolExecutor
```

严格说, 多线程的老祖宗是 `threading` 库（也是标准库）. `concurrent.futures` 只是把 `threading` 包了一层: 你不用自己 `start()` / `join()`, 交给线程池管就行, 所以下面都用它. 

但要注意, `concurrent.futures` 里装了两种完全不同的东西, 别认错:

```python
from concurrent.futures import ThreadPoolExecutor    # 线程: 一个进程内多个人干活
from concurrent.futures import ProcessPoolExecutor   # 进程: 开多个进程, 绕开 GIL
```

除了它之外, `threading`（锁 / 事件 / Barrier）、`queue`（线程安全的队列）、`time`（计时）也是官方自带的标准库, 后面用到再引入. 

requests（发请求）是需要下载的. 

___

## 函数框架

多线程的核心有两个, 一个是主线程(负责提交任务和等待), 一个是子线程函数(负责处理)

> 真正干活的是线程池里的 worker 线程. 主线程只负责把任务塞进去, 然后等. 调度这件事线程池内部那个队列自己会做. 

先看**子线程**:

```python
# 1. 定义任务函数（子线程要干的活）
# 参数可以是多个，直接往后排
import requests

def task_func(arg1, arg2):
    try:
        # TODO: 你的核心代码（比如发请求、提取数据）
        # 注意：网络请求千万别共享同一个 Session，每个线程自己开一个（下面细说）
        r = get_session().get(
            "http://target/page",
            params={"id": arg1, "k": arg2},
            timeout=5,                      # ← 这个参数一定要写, 理由见下
        )
        result = f"处理 {arg1} 和 {arg2} 完成, 长度 {len(r.text)}"
        return result
    except Exception as e:
        return f"出错: {e}"
```

`timeout=5` 这一个参数为什么必须写? 因为 requests 默认**永不超时**. 靶机一卡、网络一抖, 你这个线程就永远吊在那儿, 整个脚本跟着挂死, 只能 Ctrl+C. 多线程脚本里漏 timeout 是最常见的"跑着跑着自己不动了". 

### 为什么不能共用一个session?

Session 对象的本质是一个"连接池" + "Cookie 罐" (+ 一堆默认的 headers / params / auth). 

先说个反直觉的结论: **共享一个 Session 通常不会报错, 它只是会悄悄出错.** 

网上常见的说法是"10 个线程抢同一个 Session 的连接, 抢不到就报 Max retries exceeded" —— 这个说法是错的. urllib3 的连接池内部自带锁, 连接数满了是**排队等**, 不是报错. （`Max retries exceeded` 一般是 DNS 挂了、连接被拒、重试用完, 跟多线程抢连接没关系. ）

真正的坑是这三个:

| 问题 | 后果 |
|---|---|
| `RequestsCookieJar` 不是线程安全的 | 多个线程同时往罐子里写 cookie → cookie 串台、丢失 |
| 某个线程调了 `session.close()` | 别的线程正在用的连接被拔掉, 报 ConnectionError |
| 并发改 `session.headers` / `session.params` | 互相覆盖, 请求参数错乱 |

正确的做法是:
1. 每个子线程无状态请求(比如把某个cookie扣下来,单独放在子线程的请求函数的参数中)
2. 每个子线程单独开session —— 用 `threading.local()` 最省事, 每个线程第一次调用时建一个, 之后自动复用

```python
import threading, requests

_local = threading.local()          # 每个线程各有一份自己的储物柜

def get_session():
    """每个线程第一次调用时建一个自己的 Session, 之后复用（长连接 + 独立 cookie）"""
    if not hasattr(_local, "s"):
        s = requests.Session()
        s.headers["User-Agent"] = "Mozilla/5.0"
        _local.s = s
    return _local.s
```

1. (少用): **直接 `requests.get()`**. 它每次调用都会新建一个一次性 Session, 请求完就扔, 所以绝不会互相污染 —— 代价是**每次都要重新 TCP 握手, HTTPS 还要多做一次 TLS 握手**, 太慢了.

### 主线程

```python
import time
from concurrent.futures import ThreadPoolExecutor

if __name__ == "__main__":
    # 2. 准备一个容器存结果
    #    多线程的"完成顺序"是乱的, 所以用 {编号: 结果} 这种字典按 key 归位
    results_dict = {}

    # 3. 创建线程池（max_workers 就是并发数, 取多少下面有专门一节）
    with ThreadPoolExecutor(max_workers=32) as executor:

        # 4. 循环提交任务, 并且把 submit 的返回值（Future）存起来
        #    ⚠️ 千万别像以前那样丢着不管, 结果和异常都挂在这张单子上
        futures = {}
        for i in range(1, 101):
            futures[executor.submit(task_func, i, "固定参数")] = i

    # 当 with 缩进结束时, 说明所有线程已经跑完
    # 原理: with 退出时会调 executor.shutdown(wait=True), 相当于自动帮你 join
    print("全部执行完毕")
```

`submit()` 只是"交作业", 立刻返回一张**取货单**(Future), 不会等线程跑完. 所以 `with` 外面那句 print 之所以能等到所有线程结束, 全靠 `with` 退出时帮你 join 了一下. 如果是手搓 `threading.Thread`, 这个 `join` 就得自己写. 

___

## 结果怎么拿

`submit()` 返回的 Future 就是一张取货单, 取货有三种姿势, 对应三种需求. 

### future.result() —— 一个一个取

```python
f = executor.submit(task_func, 1, "x")
print(f.result(timeout=10))     # 货没到就阻塞等; 超过 10 秒抛 TimeoutError
```

只要一个结果、或者结果之间没关系的时候用这个, 最直白. 

### as_completed() —— 谁先好谁先给

```python
from concurrent.futures import as_completed

with ThreadPoolExecutor(max_workers=32) as executor:
    futures = {executor.submit(task_func, i, "x"): i for i in range(1, 101)}

    for f in as_completed(futures, timeout=120):     # 完成的先后顺序, 不是提交顺序
        i = futures[f]
        try:
            results_dict[i] = f.result()
        except Exception as e:
            print(f"[{i}] 失败: {e!r}")
```

适合"抢答"场景: 谁先返回用谁, 剩下的可以不等. 

注意 `results_dict[i] = ...` 这行写在这里是**安全的**, 因为它跑在主线程里, 全程只有一个线程在写. 如果换成"子线程自己往 results_dict 里塞", 就要小心了 —— 那是后面"线程安全"一节的内容. 

### executor.map() —— 一次收全, 还保序

```python
with ThreadPoolExecutor(max_workers=32) as executor:
    for url, body in zip(urls, executor.map(fetch, urls)):
        print(url, len(body))
```

`map` 有两个特点, 和 `as_completed` 正好相反:

- **返回顺序 = 提交顺序**. 哪怕第 3 个比第 1 个先完成, 它在结果里还是第 3 位
- 迭代到某个结果时, 如果那个任务抛过异常, 异常会在**迭代到它的时候**才抛出来

这个感觉有点像 `re.search` 和 `re.findall` 的区别: 前者只给你第一个, 后者全给你, 而且按文本里的原顺序排. 

### Future 会把异常藏起来

这是 90% 的"脚本结果不对但不报错"的元凶:

```python
def task_func(i):
    raise ValueError("炸了")        # 子线程里直接抛

f = executor.submit(task_func, 1)
# 主线程完全无感! 异常被 Future 悄悄收起来了, 一行日志都没有
print(f.result())                  # ← 只有这一句会重新抛出 ValueError
```

所以:

- 任务函数里 `try/except` 吞了异常 → 你只能拿到返回值, 栈信息全丢. 想留证据就 `traceback.format_exc()` 记下来
- 不吞 → 异常存在 Future 里, `.result()` 时重抛, 你能 `except` 到
- **最糟的是第三种**: 吞了异常 + 把 Future 丢了 = 永远不知道出过错

___

## 并发数开多少

`max_workers` 取值不看心情, 看你的任务主要在等什么:

| 任务在干什么 | 例子 | max_workers |
|---|---|---|
| 主要在等 | 发请求、读文件、查数据库、sleep | 20 ~ 100 |
| 主要在算 | 纯计算、爆破哈希、图像处理 | 不超过 CPU 核数, 而且最好换多进程 |

上限不是由你的机器定的, 是由**对方扛不扛得住**定的. ctfshow 就有这种题: Burp 线程开多一点直接 503, 开少一点又抢不到窗口 —— 这时候你需要的不是更大的并发, 是**可调的并发 + 退避重试**. 

对了, 503 / 429 这类响应别当成"失败", 它是在告诉你"慢点". 加个 `time.sleep(0.1)` 或者指数退避, 比死磕线程数管用. 

___

## 线程安全

前面那个 `results_dict[i] = ...` 写在主线程里是安全的. 这一节说子线程自己动手会怎样. 

先看一个经典例子:

```python
import threading, time

count = 0
def add():
    global count
    for _ in range(200_000):
        tmp = count          # 读
        time.sleep(0)        # 让出 GIL, 给别的线程可乘之机
        count = tmp + 1      # 写

ts = [threading.Thread(target=add) for _ in range(2)]
[t.start() for t in ts]; [t.join() for t in ts]
print(count)                 # 期望 400000, 实际差不多只有一半
```

`tmp = count` 和 `count = tmp + 1` 之间被插了一刀: 两个线程可能同时读到同一个旧值, 然后各自加一写回去, 中间那次加法就白做了. 

**这里有个很有意思的细节, 值得单独说. ** 如果你把 `time.sleep(0)` 删掉, 直接写最朴素的 `count += 1`, 在 Python 3.10 以后的版本上你很可能**一次都复现不出来** —— 跑两百万次, 结果一个不少. 原因在字节码: 线程切换只在**向后跳转和函数调用**处检查, 而 `count += 1` 编译出来是"读 - 加 - 写"三条连续的字节码, 中间没有检查点, 等于被 GIL 顺手保护住了. 

但这**不代表它安全**:

- 换个解释器版本、换 free-threading 构建、或者在中间插一个函数调用, 立刻就丢
- `d[k] = d.get(k, 0) + 1` 这种带方法调用的读-改-写, 从第一版就会丢

所以结论不能从"我试了没炸"推出来, 只能从"它根本不是一个原子操作"推出来. 

修法按推荐度排:

1. **别共享**(最优): 让每个线程只负责算自己那份, 结果统一交回主线程
2. **用 `queue.Queue` 传结果**: 它内部自带锁, 是官方推荐的线程间通信方式
3. **用 `threading.Lock` 包住临界区**:

```python
lock = threading.Lock()

with lock:                  # 一定要用 with, 中途抛异常也会释放锁
    count += 1
```

字典呢? 单个 `d[k] = v` 在 CPython 里靠 GIL 勉强算原子, 但 `d[k] = d.get(k, 0) + 1` 这种"读-改-写"必炸. 而且 Python 3.13 的 free-threading 版本里, 所有"靠 GIL 侥幸成立"的写法都不再成立. 所以结论记住一句: **共享容器 + 多线程写 = 加锁, 或者走 Queue. **

___

## GIL

这一节是全篇的重头戏, 前面所有"多线程很快"的说法都要在这里打个折. 

CPython 里有个东西叫 **GIL（全局解释器锁）**: 同一时刻只允许**一个**线程执行 Python 字节码. 线程 A 拿到锁跑一小会(默认 5ms, 见 `sys.getswitchinterval()`), 然后必须把锁吐出来给 B. 

你以为的并发是这样:

```
线程1 ████████████████████
线程2 ████████████████████
```

实际是这样:

```
线程1 ██  ██  ██  ██
线程2   ██  ██  ██  ██
        ↑ 每 5ms 换一次, 吃一口吐一口
```

那为什么前面发请求的多线程还是快了? 因为 **GIL 只锁"执行 Python 代码"这件事, 不锁"等网络"**. 线程卡在 socket 上等数据的时候会把 GIL 放掉, 别的线程就能趁机跑. 

所以结论只有两条:

- **IO 密集型**(等网络、等磁盘、`sleep`) → 等待期间没人占着 GIL → 多线程真的快
- **CPU 密集型**(纯计算) → 谁都抢着要 GIL → 多线程不但不快, 还要多付线程切换的开销 → **反而更慢**

不信可以自己跑:

```python
import time, threading

def io_job():
    time.sleep(0.5)             # 等的时候 GIL 会被释放

def cpu_job(n=8_000_000):
    s = 0
    for i in range(n):
        s += i
    return s

def run(fn, n):
    ts = [threading.Thread(target=fn) for _ in range(n)]
    t0 = time.perf_counter()
    [t.start() for t in ts]; [t.join() for t in ts]
    return time.perf_counter() - t0

t0 = time.perf_counter(); [io_job() for _ in range(10)]
print(f"串行 IO  : {time.perf_counter()-t0:.2f}s")   # ~5.0s
print(f"线程 IO  : {run(io_job, 10):.2f}s")          # ~0.5s

t0 = time.perf_counter(); [cpu_job() for _ in range(4)]
print(f"串行 CPU : {time.perf_counter()-t0:.2f}s")
print(f"线程 CPU : {run(cpu_job, 4):.2f}s")          # 差不多, 常常更慢

'''
输出如下:
串行 IO  : 5.00s
线程 IO  : 0.50s
串行 CPU : 0.51s
线程 CPU : 0.55s
'''
```


| 任务类型 | 典型场景 | 用什么 |
|---|---|---|
| IO 密集型 | 网络请求、读写文件、数据库、`sleep` | **多线程** / `asyncio` ✅ |
| CPU 密集型 | 纯计算、加解密、图像处理、大循环 | **多进程** ✅（多线程 ❌） |

___

## 几个常见问题

**1. daemon 线程**

```python
t = threading.Thread(target=f, daemon=True)
```

守护线程会在主线程退出时被直接停止, `finally` 都不一定跑得完. 适合"后台心跳、看门狗"这类不需要善后的活; 要写文件、要 `close()` 资源的线程, **绝不能设 daemon**. 

**2. print 交错**

多个线程同时写 stdout, 输出会互相穿插, 半行半行地粘在一起. 给 print 外面套个 `Lock`. 
```python
import threading
import time

# 1. 创建一把全局锁
print_lock = threading.Lock()

def task(name):
    time.sleep(1) # 模拟干活
    
    # 2. 上锁：如果别人占着，就在这里继续等
    with print_lock:
        # 这三步现在是一个不可分割的整体，中间绝不会被别的线程插队
        print(f"[{name}] 第一步：准备发射")
        print(f"[{name}] 第二步：发射成功")
    # 3. 出了 with 缩进，锁自动释放，下一个人可以来打印了

# 开两个线程测试
t1 = threading.Thread(target=task, args=("线程A",))
t2 = threading.Thread(target=task, args=("线程B",))
t1.start()
t2.start()
```

**3. 子线程里是 while True, 却没有停止开关**

跑起来就停不下来, 只能 Ctrl+C. 正确做法是用 `threading.Event`:

```python
stop = threading.Event()

def worker():
    while not stop.is_set():
        ...          # 干一小步
    # 命中目标的话, 在别处 stop.set() 一喊, 所有线程都退
```

**4. 共享 Session 的连接池只有 10 条**

如果你坚持共享一个 Session, 记得 `HTTPAdapter` 默认 `pool_maxsize=10`. 线程比它多的时候, urllib3 会打出 `Connection pool is full, discarding connection` 的警告 —— 连接被丢, 每丢一次就多一次握手. 要么把池子调大, 要么每线程一个 Session. 

___

## 条件竞争

前面几节都在讲"重叠等待, 省时间". 多线程还有第二种用法, 和速度无关: **让 N 个请求在同一瞬间到达**. 

典型场景就是条件竞争（TOCTOU）: 服务器先 `move_uploaded_file` 落盘, 再检查后缀, 不合格就 `unlink` 删掉. 落盘到删除之间那个窗口只有几十微秒, 你要做的就是**在这个窗口里访问一次那个文件**. 

单线程串行去点, 命中率约等于 窗口宽度 / 单次请求耗时 ≈ 1%, 基本摸不到. 并发的作用不是"更快", 而是**把探测点铺满时间轴**: 16 个线程一起 GET, 时间轴上就从"每 3ms 一个点"变成"每 3ms 十六个点", 每次上传的命中概率能到 25% 左右. 

两个专门的工具:

```python
import threading, requests

barrier = threading.Barrier(20)      # 20 个人在起跑线集合, 到齐了一起冲
stop = threading.Event()             # 命中即停的刹车

def fire(i):
    s = get_session()
    barrier.wait()                   # ← 这一句保证"同时", 比 sleep(0) 靠谱一万倍
    return s.post(URL, data={"p": i}, timeout=5)
```

调参顺序也有讲究: **先加读取线程, 还不行再加写入线程**, 别一上来就 200 线程. 打不中不是线程不够, 可能是靶机先被你打挂了. 

___

## 最后, 别忘了 with

就像写正则永远别忘了外面套 `r""` 一样, 写多线程永远别忘了外面套 `with`. 

```python
with ThreadPoolExecutor(max_workers=32) as executor:
    ...
# 出了 with, 线程一定 join 过、池子一定关了, 不用你手写 shutdown
```

手搓 `threading.Thread` 的时候, 忘写 `join` 是第一个大坑; 用 `with` 就顺便把这个坑填了. 

至于**什么时候压根不该用多线程**, 一张决策表收尾:

```
要并发处理一批任务
├─ 大部分时间在等（网络 / 文件 / 数据库 / sleep）
│   ├─ 任务就几个, 逻辑简单            → 直接串行, 别上线程
│   ├─ 任务几十到几百, 同步代码好写     → ThreadPoolExecutor  ✅ 最常用
│   └─ 上千连接、高并发                → asyncio / aiohttp
└─ 大部分时间在算（循环 / 加解密 / 图像）
    ├─ 任务天然可分                    → ProcessPoolExecutor / multiprocessing
    └─ 数据太大、进程间拷贝吃不消       → 共享内存 / numpy 向量化 / C 扩展
```

