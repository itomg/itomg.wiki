#### Web API文档生成工具推荐 http://www.csdn.net/article/2013-02-20/2814189-API_DOC_TOOLS

#### http://thetoolbox.cc/

#### treehouse
```
Learn web design, coding & much more
```
#### node custom module
```
modules/rest-api
```
#### node process.env
```
process.env.SOMETHING[DEBUG]
```
#### node
```
http://www.zhihu.com/question/19653241
2、单进程，单线程，只支持单核CPU，不能充分的利用多核CPU服务器。一旦这个进程崩掉，那么整个web服务就崩掉了。

不过以上缺点可以可以通过代码的健壮性来弥补。目前Node.js的网络服务器有以下几种支持多进程的方式：

#1 开启多个进程，每个进程绑定不同的端口，用反向代理服务器如 Nginx 做负载均衡，好处是我们可以借助强大的 Nginx 做一些过滤检查之类的操作，同时能够实现比较好的均衡策略，但坏处也是显而易见——我们引入了一个间接层。
#2 多进程绑定在同一个端口侦听。在Node.js中，提供了进程间发送“文件句柄” 的功能，这个功能实在是太有用了（貌似是yahoo 的工程师提交的一个patch） ，不明真相的群众可以看这里： Unix socket magic
#3 一个进程负责监听、接收连接，然后把接收到的连接平均发送到子进程中去处理。

在Node.js v0.5.10+ 中，内置了cluster 库，官方宣称直接支持多进程运行方式。Node.js 官方为了让API 接口傻瓜化，用了一些比较tricky的方法，代码也比较绕。这种多进程的方式，不可避免的要牵涉到进程通信、进程管理之类的东西。
此外，有两个Node.js的module：multi-node 和 cluster ，采用的策略和以上介绍的类似，但使用这些module往往有一些缺点：
#1 更新不及时
#2 复杂庞大，往往绑定了很多其他的功能，用户往往被绑架
#3 遇到问题难以解决
```
#### learn how to use 
```
htop（定位哪个进程的问题）
iftop（是否有异常的流量和ip）
iotop（定位 io 瓶颈）
```
#### learn how to debug in node
```
use node debug, node-inspector
https://github.com/node-inspector/node-inspector
```
#### npm 性能测试
```
一旦你有你的应用程序正常运行，你可能会问自己，你怎么可以监视它的性能和配置文件，以确保您的应用程序运行在最佳的速度。最简单的答案是一个卓越的服务，我称为Nodefly。

用简单的一行代码Nodefly开始监视你的应用程序内存泄漏，测量redis用了多久，mongo查询和一堆其它很酷的东西。

http://www.nodefly.com
```
#### npm
```
Node做最常见的事情之一是通过NPM安装软件包。Node有一个惊人的包管理器安装所有指定在你的package.json的manifest文件中的模块。然而，所有初学者都会碰上保持的package.json文件中您所使用的所有的模块都是最新版。

这似乎是一个痛苦的过程，总是打开的package.json来更新新模块的依赖，但许多人不知道的是npm会为你做这个！

非常简单运行 npm install – save module_name 然后 npm将自动更新你的package.json 包含正确的模块和版本，

npm install - save module_name
```
#### amazon RDS
```
??
```
#### ~~预估db1，db2每月费用~~
| # | CPU | Space | IO |
| ---:| ---:| ---:| ---:|
|     | EC2 |  |  |
| db1 Large | 0.056 * 720(40.32) + 0.240 * 720(172.79) = 213.11 | 0.10 * 408 = 40.8 | 76.31 / 13 ? Sep |
| db2 Medium | 0.120 * 720 = 86.39 | 0.10 * 408 = 40.8 | 85.02 / 13 ? Aug |
|     | RDS |  |  |
|     | Multi-AZ | Deployment |  |
| db1 Large | 0.545 * 720 = 392.40 | 0.250 * 408 = 102.00 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
| db2 Medium | 0.275 * 720 = 198.00 | 0.250 * 408 = 102.00 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
|     | Reserved | Instances | 低使用率预留实例 | 
| db1 Large | 413 / 12 + 0.325 * 720 = 268.0 | 0.10 * 408 = 40.8 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
| db2 Medium | 207 / 12 + 0.162 * 720 = 133.64 | 0.10 * 408 = 40.8 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
|     | Reserved | Instances | 中使用率预留实例 | 
| db1 Large | 942 / 12 + 0.226 * 720 = 240.72 | 0.10 * 408 = 40.8 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
| db2 Medium | 471 / 12 + 0.114 * 720 = 121.08 | 0.10 * 408 = 40.8 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
|     | Reserved | Instances | 高使用率预留实例 | 
| db1 Large | 1149 / 12 + 0.170 * 720 = 217.4 | 0.10 * 408 = 40.8 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
| db2 Medium | 575 / 12 + 0.085 * 720 = 108.2 | 0.10 * 408 = 40.8 | $0.10 每 100 万请求 <br />多可用性费率	$0.20 每月每 GB |
#### ~~Gentilis check bounce~~
```
检查当前check bounce是否仍然可以工作
或者使用nodejs重新建立一个cron job？
```