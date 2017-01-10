### 根据标签id 或者标签名字查询
tagid/tagname

<div id="tagname"></div>

地址|方法|参数|返回值
---|---|---|--- 
{domain}/2/{operate}/summary/{tag}/{1}/{10}|get|{operate} 为tagid，tag 其中之一 ；tag 为tagid或者tagname支持汉字。|返回1到10条 摘要

###返回摘要和标签

地址|方法|参数|返回值
---|---|---|--- 
{domain}/2/{operate}/summaryandtag/{tag}/{from}/{to}|get|{operate} 为tagid，tag 其中之一 ；tag 为tagid或者tagname支持汉字。|返回1到10条 摘要和标签

###只返回id

地址|方法|参数|返回值
---|---|---|--- 
{domain}/2/{operate}/ids/{tag}/{from}/{to}|get|{operate} 为tagid，tag 其中之一 ；tag 为tagid或者tagname支持汉字。|正确结果返回1到10条id ，200 返回值略
||||404 {"message":"没有数据"}
||||406 {"message":"参数不正确"}
||||500 {"message":" ****"}