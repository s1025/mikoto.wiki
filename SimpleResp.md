在doPost中加入代码：

`ReqBase reqBase = Mikoto.parse.getReq(req);`<br/>
'if(reqBase.getMsgType().equals(MsgType.TEXT)){'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;'ReqText reqText = (ReqText)reqBase;'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;'Mikoto.api.passive.sendRespText(reqText, "mikoto:"+reqText.getContent(), resp);'<br/>
'}'

重启服务，发送文字消息给公众号，公众号会返回原内容，并加上mikoto前缀。