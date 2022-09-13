## Java 基础
### 数据结构
HashMap
HashTable
CurrentHashMap
* segment+ volatile
ArrayList
CopyOnWriteArrayList
* 使用ReentrantLock 控制只有一个线程可以写入

LinkedBlockingQueue
* head last
* putLock takeLock
* notEmpty notFull
SynchronousQueue


### 线程&多线程
* extend Thread
* new Thread(new Runable)
* AsyncThread
* HandlerThread
* Handler + looper + MessageQueue
* IntentService 用于执行后台耗时的任务，当任务执行后它会自动停止，同时由于IntentService是服务的原因，这导致他的优先级比单纯的线程要高很多，所以IntentService比较适合执行一些高优先级的后台任务，因为它的优先级高不容易被系统杀死


### 线程池
ThreadPoolExecutor
    * FixThreadPool：这是一种线程数量固定的线程池，当线程处于空闲的时候，并不会被回收，除非线程池被关闭了。
    * CachedThreadPool：这是一种线程数量不定的线程池，它只有非核心线程，并且最大线程数为Integer.MAX_VALUE。
    * ScheduledThreadPool：它的核心线程数量是固定的，而非核心线程数是没有限制的，并且当非核心线程闲置时会被立即回收。
    * SingleThreadExecutor：这类线程池内部只有一个核心线程，它确保所有的任务都在同一个线程中按顺序执行。

corePoolSize
maximumPoolSize
keepAliveTime 
单位
任务队列
threadFactory
拒绝策略 默认 AbortPolicy RejectedExecutionException

PriorityThreadPoolExecutor
#### 拒绝策略
CallerRunsPolicy
NoOpREHandler

#### 线程池的底层是如何做复用的

