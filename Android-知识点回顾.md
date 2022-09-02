
## Android
4. activity启动模式 举例 
standard 每次调用 startActivity都创建
singleTop 栈顶复用 onNewInstance activity内部fragment 可以通过startActivity传递参数 
singleTask clean top 多activity 填写信息表单 最后一步确认
singleInstance  小程序  

FLAG_ACTIVITY_NEW_TASK
FLAG_ACTIVITY_SINGLE_TOP
FLAG_ACTIVITY_CLEAR_TOP

5. handler looper 机制原理  底层是如何绑定线程的


6. 事件分发

### 第三方源码阅读 
#### okhttp 
Call  Dispatcher
##### OkHttpClient
这个是整个OkHttp的核心管理类，所有的内部逻辑和对象归OkHttpClient统一来管理，它通过Builder构造器生成，构造参数和类成员很多，这里先不做具体的分析。
##### Request 和Response
Request是我们发送请求封装类，内部有url, header , method，body等常见的参数，Response是请求的结果，包含code, message, header,body ；这两个类的定义是完全符合Http协议所定义的请求内容和响应内容。
##### RealCall
负责请求的调度（同步的话走当前线程发送请求，异步的话则使用OkHttp内部的线程池进行）；同时负责构造内部逻辑责任链，并执行责任链相关的逻辑，直到获取结果。虽然OkHttpClient是整个OkHttp的核心管理类，但是真正发出请求并且组织逻辑的是RealCall类，它同时肩负了调度和责任链组织的两大重任，接下来我们来着重分析下RealCall类的逻辑。
RealCall类并不复杂，有两个最重要的方法，execute() 和 enqueue()，一个是处理同步请求，一个是处理异步请求。跟进enqueue的源码后发现，它只是通过异步线程和callback做了一个异步调用的封装，最终逻辑还是会调用到execute()这个方法，然后调用了getResponseWithInterceptorChain()获得请求结果。

* client.interceptors
* RetryAndFollowUpInterceptor
    * 当请求内部抛出异常时，判定是否需要重试
        * 规则1: client的retryOnConnectionFailure参数设置为false，不进行重试
        * 规则2: 请求的body已经发出，不进行重试
        * 规则3: 特殊的异常类型不进行重试（如ProtocolException，SSLHandshakeException等）
        * 规则4: 没有更多的route（包含proxy和inetaddress），不进行重试
    * 当响应结果是3xx重定向时，构建新的请求并发送请求
* BridgeInterceptor
    * 负责把用户构造的请求转换为发送到服务器的请求 、把服务器返回的响应转换为用户友好的响应，是从应用程序代码到网络代码的桥梁
    * 设置内容长度，内容编码
    * 设置gzip压缩，并在接收到内容后进行解压。省去了应用层处理数据解压的麻烦
    * 添加cookie
    * 设置其他报头，如User-Agent,Host,Keep-alive等。其中Keep-Alive是实现连接复用的必要步骤
* CacheInterceptor
    * 通过Request尝试到Cache中拿缓存，当然前提是OkHttpClient中配置了缓存，默认是不支持的。
    * 根据response,time,request创建一个缓存策略，用于判断怎样使用缓存。
    * 如果缓存策略中设置禁止使用网络，并且缓存又为空，则构建一个Response直接返回，注意返回码=504
    * 缓存策略中设置不使用网络，但是又缓存，直接返回缓存
    * 接着走后续过滤器的流程，chain.proceed(networkRequest)
    * 当缓存存在的时候，如果网络返回的Resposne为304，则使用缓存的Resposne。
    * 构建网络请求的Resposne
    * 当在OkHttpClient中配置了缓存，则将这个Resposne缓存起来。
    * 缓存起来的步骤也是先缓存header，再缓存body。
    * 返回Resposne
* ConnectInterceptor
    * 
* client.networkInterceptors
* CallServerInterceptor
    * 向服务器发送 request header
    * 如果有 request body 向服务器发送
    * 读取 response header 构造Response
    * 如有 response body 在3的基础上构建新的response
 
### glide 
* Glide.with
    * 创建Glide实例
    * 获取RequestManager
* requestManager.load
    * 获取RequestBuilder
    * 生成Request
* request.into
    * 生成 Target
    * 调用 request.begin 启动加载请求
    * 调用 Engine.load 加载请求
    * 构建EngineJob 使用线程池启动 DecodeJob
    * 通过原始数据选取合适的ModelLoader
    * 使用DateFetcher 加载原始数据
    * 使用编码器将数据写入本地文件缓存
    * 根据原始数据类型 选用合适的解码器
    * 将原始数据按照图片大小以及Option按需加载
    * 将资源缓存至内存缓存
    * 将图片设置到imageView上
### recyclerview  
* mAttachedScrap mChangedScrap 
* mCachedViews DEFAULT_CACHE_SIZE =2 从屏幕上完全移除的viewHolder 
* mViewCacheExtension 自定义缓存
* mRecyclerPool DEFAULT_MAX_SCRAP = 5 如果mCachedViews 
### imageloader

## Conference&MediaSDK

## DanmuSDK

## IMDSK
### protobuf

### 涉及到的数据结构
* CountDownLatch
* ConcurrentHashMap  
    线程安全的HashMap 多线程性能比较好
* CopyOnWriteArrayList
* ConcurrentLinkedQueue 
    并发非阻塞
* ConcurrentLinkedQueue使用约定：
    1:不允许null入列
    2:在入队的最后一个元素的next为null
    3:队列中所有未删除的节点的item都不能为null且都能从head节点遍历到
    4:删除节点是将item设置为null, 队列迭代时跳过item为null节点
    5:head节点跟tail不一定指向头节点或尾节点，可能存在滞后性
* LinkedBlockingDeque  
    * 支持双向并发插入取出
    * 支持FIFO FILO
    * 可选容量的(防止过度膨胀)
* PriorityBlockingQueue
    无界队列 可以一直添加  每次添加都会排序 
* LinkedHashMap

### 项目业务实现 
  项目使用netty提供的websocket 和 protobuf 实现端侧 IM 功能
   对外封装 handler 使用户可以通过handler 

* 一个module 对应一个 handler 可能会产生多个connection 
* KeyIndex 端到端加密
* 
* Sender 和connection 一一对应 
* Resolver 和connection 一一对应 
* Dispatcher 全局单例
    * 优势 占用系统资源整体可控 只用一个线程池
    * 劣势 所有module 走统一个下发线程池 性能瓶颈
    * 改成 handler 成员变量的好处  
        * 特殊命令处理 登陆冲突可以 单独

### 比亚迪 一面考察点
1. MVC/MVP/MVVM 框架 设计模式 设计思想 框架优势 
2. 事件分发机制 ViewRootImpl 
3. 性能优化方案 布局优化 绘制优化 网络优化 APK优化 内存优化 卡顿优化 耗电优化 ListView/RecycleView BitMap/图片优化 数据库SQLite优化 稳定性优化
    * 流畅 解决卡顿
    * 稳定 解决内存溢出 崩溃
    * 低功耗 耗电 流量 网络慢
    * 小安装包 
4. AIDL 定义 优点 语法 数据类型 文件种类 运行原理 项目结构工作原理
5. 屏幕适配 自定义View 绘制流程
    * 屏幕尺寸 (屏幕物理尺寸 一般用对角线长度表示) 分辨率 (屏幕物理属性 实际像素点个数)  像素密度(单位长度下屏幕像素点个数  1dp = 160ppi 时1px长度)  三者关系
     [android 尺寸对照](https://pic2.zhimg.com/80/v2-593a752c1464aa91afbc16f36ae4e361_720w.jpg)
     [ios 尺寸对照](https://pic3.zhimg.com/80/v2-538448f581078c444b0716cf356f6e1e_720w.jpg)
    * 屏幕适配方案 
        * dp 加上自适应布局
        * 更具dp 动态算出 像素值
6. 源码 


### 优化经验
#### zrgj
* modulestate 统一
* 数据结构优化 
* 登陆冲突信令 和 websocket断开回调 无法保证前者先执行
    * 加时延
    * websocket断开时携带断开原因
    * websocket 断开生成一个自定义事件 放到下发队列里执行
* 登陆重连时 连错了
* [拉黑的用户发消息一直转圈圈] 带err 的 TextMessage 跨站场景下  走到了 多端下发场景  被当成未完成消息丢弃了  
* [美颜预览偶现闪退] 美颜预览退出没有release rtcEngine导致会议拿到的rtcEngine与基座美颜预览拿到的是同一个对象 退出会议会release rtcEngine再进入美颜预览的话 调用已经被释放资源的rtcEngine.startPreview闪退
* 不到万不得已不申请敏感权限
    1. 去除 进入【会议】或【预览】页面之前的权限请求，即 发起会议 加入会议 列表加入 详情加入 四处入口去除权限申请，统一进入【会议/预览】页面申请
    2. 根据基座设置 动态获取最小权限
#### zjdf
有朋 迈点

* 边下边播 

* HLS TS文件  m3u8
#### yckj
画画吧 epub解析

#### cpkj

## 内存优化
### caipu
爆炸物检测

图像还原算法 使用尽可能小的基础数据类型进行运算 而不是封装类型

区域范围 圆形->方形

使用jni 调用颜色模型转换算法

缓存蓝牙设备信息 加速重连

### yanchuan
[绘制优化]悬浮动画 gif -> lottile 
[绘制优化]日历控件 是用viewpager 加 1000个 item 生成的 RecyclerView +  ArrayList 动态加载更多

### dongfang
[启动优化] 推迟第三方sdk初始化时间  Application 瘦身(静态变量,业务动作,耗时操作) 地图ipo  MainActivity 减少onCreate方法工作量(布局复杂度 层级 耗时操作)  
[绘制优化] 图标 png->svg
[内存优化] 首页多个recyclerview 存在样式一样的 item 复用同一个RecycledViewPool
[省流]接口本地 文件缓存 每个证书课程一般不会变动  本地缓存课程列表json  + 版本号 课程更新的时候 同时修改版本号
[接口key精简]

[增量更新 本地功能验证可行 需要服务器支持] 
[未落地 GraphQL]

### zhongruan

