# XiaoFeng

![fayelf](https://user-images.githubusercontent.com/16105174/197918392-29d40971-a8a2-4be4-ac17-323f1d0bed82.png)

![GitHub top language](https://img.shields.io/github/languages/top/zhuovi/xiaofeng?logo=github)
![GitHub License](https://img.shields.io/github/license/zhuovi/xiaofeng?logo=github)
![Nuget Downloads](https://img.shields.io/nuget/dt/xiaofeng?logo=nuget)
![Nuget](https://img.shields.io/nuget/v/xiaofeng?logo=nuget)
![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/xiaofeng?label=dev%20nuget&logo=nuget)

Nuget：XiaoFeng

| QQ群号 | QQ群 | 公众号 |
| :----:| :----: | :----: |
| 748408911  | ![QQ 群](https://user-images.githubusercontent.com/16105174/198058269-0ea5928c-a2fc-4049-86da-cca2249229ae.png) | ![畅聊了个科技](https://user-images.githubusercontent.com/16105174/198059698-adbf29c3-60c2-4c76-b894-21793b40cf34.jpg) |


源码： https://github.com/zhuovi/xiaofeng

教程： https://www.yuque.com/fayelf/xiaofeng

其中包含了Redis,Memcached,Socket,Json,Xml,ADO.NET数据库操作兼容以下数据库（SQLSERVER,MYSQL,ORACLE,达梦,SQLITE,ACCESS,OLEDB,ODBC等数十种数据库）,正则表达式,QueryableX(ORM)和EF无缝对接,FTP,网络日志,调度,IO操作,加密算法(AES,DES,DES3,MD5,RSA,RC4,SHA等常用加密算法),超级好用的配置管理器,应用池,类型转换等功能。


## XiaoFeng

XiaoFeng generator with [XiaoFeng](https://github.com/zhuovi/XiaoFeng).

## Install

.NET CLI

```
$ dotnet add package XiaoFeng --version 3.4.2
```

Package Manager

```
PM> Install-Package XiaoFeng -Version 3.4.2
```

PackageReference

```
<PackageReference Include="XiaoFeng" Version="3.4.2" />
```

Paket CLI

```
> paket add XiaoFeng --version 3.4.2
```

Script & Interactive

```
> #r "nuget: XiaoFeng, 3.4.2"
```

Cake

```
// Install XiaoFeng as a Cake Addin
#addin nuget:?package=XiaoFeng&version=3.4.2

// Install XiaoFeng as a Cake Tool
#tool nuget:?package=XiaoFeng&version=3.4.2
```
# XiaoFeng 类库包含库
| 命名空间 | 说明 | 包含功能 | 所属类库 | 开源状态 |
| :----| :----: | :---- | :----: | :----: |
| XiaoFeng.Prototype | 扩展库 | ToCase 类型转换<br/>ToTimestamp,ToTimestamps 时间转时间戳<br/>GetBasePath 获取文件绝对路径,支持Linux,Windows<br/>GetFileName 获取文件名称<br/>GetMatch,GetMatches,GetMatchs,IsMatch,ReplacePatten,RemovePattern 正则表达式操作<br/> | XiaoFeng.Core | √ |
| XiaoFeng.Net | 网络库 | XiaoFeng网络库，封装了Socket客户端，服务端（Socket,WebSocket），根据当前库可轻松实现订阅，发布等功能。  | XiaoFeng.Net | √ |
| XiaoFeng.Http | 模拟请求库 | 模拟网络请求 |
| XiaoFeng.Data | 数据库操作库 | 支持SQLSERVER,MYSQL,ORACLE,达梦,SQLITE,ACCESS,OLEDB,ODBC等数十种数据库  | XiaoFeng.Core | √ |
| XiaoFeng.Cache | 缓存库 |  内存缓存,Redis,MemcachedCache,MemoryCache,FileCache缓存 | XiaoFeng.Core | √ |
| XiaoFeng.Config | 配置文件库 | 通过创建模型自动生成配置文件，可为xml,json,ini文件格式  | XiaoFeng.Core | √ |
| XiaoFeng.Cryptography | 加密算法库 | AES,DES,RSA,MD5,DES3,SHA,HMAC,RC4加密算法  | XiaoFeng.Core | √ |
| XiaoFeng.Excel | Excel操作库 | Excel操作，创建excel,编辑excel,读取excel内容，边框，字体，样式等功能  | XiaoFeng.Excel | √ |
| XiaoFeng.Ftp | FTP请求库 | FTP客户端  | XiaoFeng.Ftp | √ |
| XiaoFeng.IO | 文件操作库 | 文件读写操作  | XiaoFeng.Core | √ |
| XiaoFeng.Json | Json序列化，反序列化库 | Json序列化，反序列化库 | XiaoFeng.Core | √ |
| XiaoFeng.Xml | Xml序列化，反序列化库 | Xml序列化，反序列化库 | XiaoFeng.Core | √ |
| XiaoFeng.Log | 日志库 | 写日志文件,数据库 | XiaoFeng.Core | √ |
| XiaoFeng.Memcached | Memcached缓存库 | Memcached中间件,支持.NET框架、.NET内核和.NET标准库,一种非常方便操作的客户端工具。实现了Set,Add,Replace,PrePend,Append,Cas,Get,Gets,Gat,Gats,Delete,Touch,Stats,Stats Items,Stats Slabs,Stats Sizes,Flush_All,Increment,Decrement,线程池功能。 | XiaoFeng.Memcached | √ |
| XiaoFeng.Redis | Redis缓存库 | Redis中间件,支持.NET框架、.NET内核和.NET标准库,一种非常方便操作的客户端工具。实现了Hash,Key,String,ZSet,Stream,Log,List,订阅发布,线程池功能; | XiaoFeng.Redis | √ |
| XiaoFeng.Threading | 线程库 | 线程任务,线程队列  | XiaoFeng.Core | √ |
| XiaoFeng.Mvc | 低代码WEB开发框架 | .net core 基础类，快速开发CMS框架，真正的低代码平台，自带角色权限，WebAPI平台，后台管理，可托管到服务运行命令为:应用.exe install 服务名 服务说明,命令还有 delete 删除 start 启动  stop 停止。 | XiaoFeng.Mvc | X |
| XiaoFeng.Proxy | 代理库 | 开发中 | XiaoFeng.Proxy | √ |
| XiaoFeng.TDengine | TDengine 客户端 | 开发中 | XiaoFeng.TDengine | √ |
| XiaoFeng.GB28181 | 视频监控库，SIP类库 | 开发中 | XiaoFeng.GB28181 | √ |









































