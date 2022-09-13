## Android
### activity启动模式 举例 
* standard 每次调用 startActivity都创建
* singleTop 栈顶复用 onNewInstance activity内部fragment 可以通过startActivity传递参数 
* singleTask clean top 多activity 填写信息表单 最后一步确认
* singleInstance  小程序  

FLAG_ACTIVITY_NEW_TASK
FLAG_ACTIVITY_SINGLE_TOP
FLAG_ACTIVITY_CLEAR_TOP

### handler looper 机制原理  底层是如何绑定线程的

### MVC MVP MVVM
|||优点|缺点|
|---|---|---|---|
|MVC||1.业务逻辑都分离到Controller中,模块化程度高2.相对于mvp文件少更轻量|1.测试困难依赖View
|MVP||1.便于测试,Presenter对View操作 是通过接口方法调用 不依赖具体实现2.view不依赖model 复用性高|会生成很多模板文件 相较于MVVM 有大量的手动同步代码 维护困难
|MVVM||不需要手动同步view model 可维护性高2.测试简单 只需要保证Model正确性 View就正确|1.简单的图形界面不适用 2.数据绑定在 xml文件中 无法断点debug 布局文件没有复用性

面向对象六大原则
* 单一职责原则：一个类中应该是一组相关性很高的函数，数据的封装。两个完全不一样的功能就不应该放在一个类中。
* 开闭原则：对修改封闭，对扩展放开。
* 里氏替换原则：抽象和继承；所有引用基类的地方必须能透明的使用其子类的对象。
* 依赖倒置原则：抽象不应该依赖细节，细节应该依赖抽象。
* 接口隔离原则：将大接口改成多个小接口。
* 迪米特原则：也称为最少知识原则，一个对象应该对另一个对象有最少的了解。

### 事件分发

### 设计模式
1. 建造者模式 builder Dialog
2. 单例模式 ActivityManager AccessibilityManager
3. 原型模式 实现 Cloneable intent clone
4. 工厂方法 BitmapFactory 静态工厂
5. 策略模式 动画差值器 线程池创建
6. 责任链 触摸事件下发
7. 观察者模式 ListView adapter
8. 模板方法  AsyncTask Activity
9. 代理模式 WindowManagerImpl->WindowManagerGlobal
10. 装饰器模式 ContextThemeWrapper 
11. 外观模式 sdk 对外 api

## 双亲委派机制
## 热修复
## 插件化