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

在公司上班的正真上班的第一天，发现的jsp页面上，设置了response HTTP头，是设置了这三个属性： 
Cache-Control: no-cache，Cache-Control:no-store，Expires 
这三个属性都是和网页的缓存有关。

HTTP1.0
HTTP1.0中通过Pragma 控制页面缓存，通常设置的值为no- cache，不过这个值不这么保险，通常还加上Expires置为0来达到目的。但是如我们刻意需要浏览器或缓存服务器缓存住我们的页面这个值则要设置为 Pragma。

HTTP1.1
HTTP1.1中启用Cache-Control 来控制页面的缓存与否，这里介绍几个常用的参数：

no-cache，浏览器和缓存服务器都不应该缓存页面信息；
public，浏览器和缓存服务器都可以缓存页面信息；
no-store，请求和响应的信息都不应该被存储在对方的磁盘系统中；
must-revalidate，对于客户机的每次请求，代理服务器必须想服务器验证缓存是否过时
目前Cache-Control请求字段被各个浏览器支持的较好，其优先级也比较高，当和别的字段（如Expires）一起用时，会覆盖其他字段。

Expires
表示存在时间，允许客户端在这个时间之前不去检查（发请求），等同max-age的 效果。但是如果同时存在，则被Cache-Control的max-age覆盖。 格式： Expires ：时间，后面跟一个时间或者日期，超过这个时间后缓存失效。也就是浏览器发出请求之前，会检查这个时间是否失效，若失效，则浏览器会重新发出请求。

版权
```

[Django restframework Token拥有不过期的认证](https://www.cnblogs.com/brad1994/archive/2017/04/10/6691106.html)
```
REST框架中的Token认证不像Session认证一样，它是没有办法设置过期时间的，但是有时我们需要对Token做过期验证，比如说用户在A设备登陆之后获取一个Token，如果用户在没有清空浏览器缓存的情况下，Token将一直保存在缓存中，一周后在访问依旧有效，但我们并不希望这样，我们觉得Token认证应该和Session一样都有过期时间，过期之后作废。


```

【参考博客http://www.kennethlange.com/posts/Boost-Your-REST-API-with-HTTP-Caching.html】
https://stackoverflow.com/questions/2095520/fighting-client-side-caching-in-django
QodeCore:

    # catch all others because of how history is handled by react router - cache this page because it will never change
    url(r'', cache_page(settings.PAGE_CACHE_SECONDS)(base_views.IndexView.as_view()), name='index'),
]


【https://nicolaiarocci.com/how-to-add-a-je-suis-charlie-header-to-api-responses/】
https://juejin.im/entry/
https://blog.csdn.net/cfy137000/article/details/79189252