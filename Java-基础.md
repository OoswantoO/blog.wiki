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

ThreadPoolExecutor
线程池
corePoolSize
maximumPoolSize
keepAliveTime 
单位
任务队列
threadFactory

PriorityThreadPoolExecutor
#### 拒绝策略
CallerRunsPolicy
NoOpREHandler



