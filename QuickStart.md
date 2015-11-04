##环境搭建

1.导入jar：

将mikoto的jar包及相关依赖包导入到项目中，依赖包在mikoto包中的lib目录下。

2.参数配置：

本框架的所需参数都会保存在 WEB-INF 下的 kuroko.properties 文件中

`[WebChat]`

`appid = `

`appsecret = `

`token = `

`[DB]`

`url = `

`user = `

`passwd =`

3.添加监听器：

com.s1025.kuroko.KurokoListener

##配置Servlet

创建新的servlet，在其doGet方法中加入代码：

`Mikoto.validate(req, resp);`

之后将servlet在web.xml中配置好，其他MVC框架同理

##配置url

在开发者中心中配置服务器，url填入上面servlet的url，token中填入web.xml中写的token参数，密钥现在随便填写一个，选择明文模式，点击提交，出现成功窗口表明微信平台接入成功。