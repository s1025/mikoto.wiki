##引入mikoto

下载好mikoto的jar包后，将其和相关依赖包添加到web项目的lib目录下即可

##配置web.xml

`<listener>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`<listener-class>com.fkxpjj.mikoto.MikotoListener</listener-class>`<br/>
`</listener>`<br/>
`<context-param>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`<param-name>appid</param-name>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`<param-value>appid-value</param-value>`<br/>
`</context-param>`<br/>
`<context-param>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`<param-name>appsecret</param-name>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`<param-value>appsecret-value</param-value>`<br/>
`</context-param>`<br/>
`<context-param>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`<param-name>token</param-name>`<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`<param-value>token-value</param-value>`<br/>
`</context-param>`<br/>

配置一个listener和三个参数，appid和appsecret在开发者中心中直接查看，token随便填写

##配置Servlet

创建新的servlet，在其doGet方法中加入代码：

`Mikoto.validate(req, resp);`

之后将servlet在web.xml中配置好，其他MVC框架同理

##配置url

在开发者中心中配置服务器，url填入上面servlet的url，token中填入web.xml中写的token参数，密钥现在随便填写一个，选择明文模式，点击提交，出现成功窗口表明微信平台接入成功。