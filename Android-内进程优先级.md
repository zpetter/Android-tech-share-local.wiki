前台进程
当前的前台的Activity 已经调用了onResume方法，没调用onPause
任何一个进程，如果绑定了前台Activity的服务，同样赋予前台优先级，正与前台服务交互的contentprovider也是如此。
在接收一个关键生命周期方法时，例如oncreate onstartcommend ondestroy onreceive会让一个进程临时提为前台进程

可见进程
当你调用运行时权限对话框时，前台activity通过对话框启动一个新的activity或者透明的activity，例如时钟，天气，输入法

服务进程
在后台做处理（加载数据）而没有成为前台进程的应用
onStartCommand() 返回的常量，如果你的服务由于内存压力被杀掉，它表示控制什么发生什么
START_STICKY 表示你希望系统可用的时候自动重启你的服务，但你不关心是否能获得最后一次的 Intent （例如，你可以重建自己的状态或者控制自己的 start/stop 生命周期）。
START_REDELIVER_INTENT 是为那些在被杀死之后重启时重新获得 Intent 的服务的，直到你用传递给 onStartCommand() 方法的 startId 参数调用 stopSelf() 为止。这里你会使用 Intent 和 startId 作为队列完成工作。
START_NOT_STICKY 用于那些杀掉也没关系的服务。这适合那些管理周期性任务的服务，它们只是等待下一个时间窗口工作。

后台进程
当点击了Home件，Activity onstop（）

空进程
没有任何东西在内运行的进程，有些程序，比如BTE，在程序退出后，依然会在进程中驻留一个空进程，这个进程里没有任何数据在运行，作用往往是提高该程序下次的启动速度或者记录程序的一些历史信息。
这部分进程无疑是应该最先终止的