[Stack Overflow](https://stackoverflow.com/questions/28836657/http-caching-with-authorization)
```
“缓存绝不能存储对任何请求的响应，除非：缓存理解请求方法并将其定义为可缓存的，并且......授权标头字段（参见[RFC7235]的第4.2节）不会出现在请求，...“
```
Django Rest Framework
```
Standard HttpResponse attributes
The Response class extends SimpleTemplateResponse, and all the usual attributes and methods are also available on the response. For example you can set headers on the response in the standard way:

response = Response()
response['Cache-Control'] = 'no-cache'
网页的缓存是由HTTP消息头中的“Cache-control”来控制的，常见的取值有private、no-cache、max-age、must-revalidate等，默认为private。
no-cache	必须先与服务器确认返回的响应是否被更改，然后才能使用该响应来满足后续对同一个网址的请求。
因此，如果存在合适的验证令牌 (ETag)，no-cache 会发起往返通信来验证缓存的响应，如果资源未被更改，可以避免下载。
[这个属性是处理跨浏览器缓存问题的最有效的方法。](https://baike.baidu.com/item/Cache-control?fr=aladdin)
```
