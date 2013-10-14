#### learn how to use 
```
htop（定位哪个进程的问题）
iftop（是否有异常的流量和ip）
iotop（定位 io 瓶颈）

http://www.zhihu.com/question/19653241
#1 开启多个进程，每个进程绑定不同的端口，用反向代理服务器如 Nginx 做负载均衡，好处是我们可以借助强大的 Nginx 做一些过滤检查之类的操作，同时能够实现比较好的均衡策略，但坏处也是显而易见——我们引入了一个间接层。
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