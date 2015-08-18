##监听器

mikoto的监听器需要三个参数，其中token是验证用的，在服务器上的配置需要和在开发者中心中写的一样。<br/>
appid和appsecret是开发者标识，在开发者中心中查看，这个为第三方唯一标识，调用微信接口时需要用到。

##验证

在填写好服务器配置，点击提交时，会以get的形式携带4个参数请求填写的url，在这里用到了一个Mikoto.validate的静态方法，传入req和resp，就可完成验证过程。

##url

在配置服务器后，用户向微信公众号发送的消息将会以post的形式用xml的格式发送到url上，并获得一个xml响应。<br/>
所有有关微信客户端的请求都会转发到url，而一些主动请求，比如创建菜单，上传素材等直接在后台请求微信服务器就行了，在本地也可以操作。

##请求模型

`ReqBase reqBase = Mikoto.parse.getReq(req);`<br/>
这个语句将返回一个ReqBase对象，此类为所有请求对象的父类，用一个MsgType字段区分请求类型。<br/>
MsgType中包含了所有的类型，将MsgType.TEXT和ReqBase的MsgType比较，如果是文字内容的话执行下面操作。<br/>
`ReqText reqText = (ReqText)reqBase;`<br/>
将对象转为ReqText对象<br/>
'Mikoto.api.passive.sendRespText(reqText, "mikoto:"+reqText.getContent(), resp);'<br/>
此句将发送一个文字响应给微信客户端，参数为：请求对象（需要获得一些参数，比如是谁发送的），需要返回的文字，resp

##结束

因为所有的请求都发送到一个url上，所以要在同一个地方根据不同的请求去响应不同的消息。更多的用法后面会讲到。