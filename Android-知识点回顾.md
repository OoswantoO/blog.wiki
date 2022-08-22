
## Android
4. activity启动模式 举例 
standard 每次调用 startActivity都创建
singleTop 栈顶复用 onNewInstance activity内部fragment 可以通过startActivity传递参数 
singleTask clean top 多activity 填写信息表单 最后一步确认
singleInstance  小程序  

FLAG_ACTIVITY_NEW_TASK
FLAG_ACTIVITY_SINGLE_TOP
FLAG_ACTIVITY_CLEAR_TOP

5. handler looper 机制原理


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
 
glide recyclerview  imageloader

8. 项目业务实现 

9. 优化经验
