### Tarrasque的安装
    要安装 Tarrasque 首先需要下载源码，将源码解压至可访问的 WebServer 目录下，然后将 Tarrasque 目录下的 Storage 赋予 读写(rwx) 权限。
    操作完成后可以访问 [WebHost]/Tarrasque/ViewPage/ 进入管理界面(管理界面没有密码控制所以不建议开放至外网，或者可以自己添加密码及权限控制)。

### 自带插件 Cron 的配置
    框架自带定时任务 Cron 插件，如果需要使用 Cron 功能，需要在主机的计划任务中添加执行 - [WebServerRoot]/Tarrasque/Storage/Cron/Bash/shell 执行步长默认为 60S/Tick，步长可以根据需求在后台中修改

### 自带插件 Database 的配置
    框架自带数据插件 Database，可以再后台中修改数据库配置

### 自带插件 Installer 的使用
    框架自带插件安装器 system-installer 可以在后台查看已安装的插件，并且可以上传插件，解决插件依赖

### 自带插件 Log 的使用
    框架自带日志插件，其他插件的错误均会汇聚至此插件进行处理记录
    