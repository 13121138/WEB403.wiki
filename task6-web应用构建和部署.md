#Web应用构建和部署

##目录

###1.Tomcat简介

###2.构建原则

###3.通信协议

###4.客户端技术

###5.服务端技术

###6.应用开发框架

###7.构建工具

###8.部署原则

###9.准备工作

###10.应用部署

###11.数据库部署

#一、Tomcat简介
功能强大的Servlet/JSP服务器

符合Servlet API规范2.3

符合JSP规范1.2的JSP编译器和运行环境

丰富的应用实例和Web历程

与Apache的完美结合

具有跨平台特点
#二、构建原则
基于Web应用构建原则：

（1）准备原则 

（2）选择原则 

（3）编码原则 

（4）内容管理 

（5）创作原则 

（6）集成原则 

（7）重构原则 

（8）测试原则

#三、通信协议
本组项目采用 HTTP（HyperText Transfer Protocol）超文本传输协议 ，
它支持客户/服务器模式(Client/Server)，具有简单快速、资源灵活多样、无连接、无状态、双向传输、支持高速缓存、支持代理的特点。
生鲜食品交易系统要求生成订单，采用Session在访问期间在不同的页面间传输数据以解决HTTP协议无状态的问题，
一个Session可以包括数次HTTP的请求和应答，
比Cookie更简单更安全地在客户端与服务器之间保持状态。
该Web应用中Session具有myCart,userInfo,shopInfo属性
# 四、客户端技术
CSS：控制页面布局及样式安排
JavaScript/AJAX：与服务器异步通信
# 五、服务端技术
JSP：在静态html文件中嵌入Java语句，动态控制html页面显示
Servlet：Web服务器或应用程序服务器的一部分，用于在发送的请求和响应之上提供网络服务，解码基于MIME的请求，格式化基于MIME的响应
#六、应用开发框架
JavaEE开发框架：按照MVC开发模式将模型，界面，控制分开
jQueryWeb层开发框架：简化Html与JavaScript之间的操作
#七、构建工具
 Eclipse：开放源代码的，基于Java的可扩展开发平台，通过插件组建开发环境
#八、部署原则
管理客户对Web应用增量的期望；
安装与测试交付包；
交付前建立支持制度；
先改正有缺陷的Web应用，然后再交付。
#九、准备工作
工具：windows操作系统、jdk、eclipse、Tomcat，Mysql
操作：在windows操作系统上安装jdk、tomcat、Mysql、eclipse，配置JAVA_HOME，Path，CLASSPATH；配置tomat/conf目录下server.xml，指明端口号8080
#十、应用部署
1.把应用目录拷贝到$TOMCAT_HOME/webapps/目录下面，Tomcat为根据目录结构，自动分配一个context
2.把应用的.war包拷贝到$TOMCAT_HOME/webapps/目录下面,Tomcat会根据.war包的目录结构，展开此运行包，分配context构成运行环境
#十一、数据库部署
配置Mysql数据库连接（mysql-connector-java-5.0.7-bin.jar)
