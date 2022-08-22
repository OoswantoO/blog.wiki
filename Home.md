activity启动模式 举例 
standard 每次调用 startActivity都创建
singleTop 栈顶复用 onNewInstance activity内部fragment 可以通过startActivity传递参数 
singleTask clean top 多activity 填写信息表单 最后一步确认
singleInstance  小程序  

FLAG_ACTIVITY_NEW_TASK
FLAG_ACTIVITY_SINGLE_TOP
FLAG_ACTIVITY_CLEAR_TOP
