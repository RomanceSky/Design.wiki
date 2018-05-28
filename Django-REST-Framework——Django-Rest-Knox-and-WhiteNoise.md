第三方包

Django-Rest-Knox[网址](http://james1345.github.io/django-rest-knox/installation/)

DRF令牌限制为每个用户一个。这并不利于从多个设备安全地签名，因为令牌是共享的。它还要求在需要服务器端注销时将所有设备注销(即删除令牌)。

Knox为登录视图提供了一个令牌，允许每个客户端有自己的令牌，当客户端注销时，它会在服务器端被删除。

Knox还为登录的客户端提供了一个选项，以删除服务器所拥有的所有令牌——迫使所有客户机重新进行身份验证。

DRF令牌存储在数据库中未加密。这将允许攻击者不受限制地访问带有标记的帐户，如果数据库被破坏。

Knox令牌只能以加密的形式存储。即使数据库在某种程度上被窃取，攻击者也无法使用被窃取的凭证进行登录。

DRF标记跟踪它们的创建时间，但是没有内置的令牌机制。Knox令牌可以在应用程序设置中配置过期(默认为10小时)。

不与rest_framework.authtoken同时使用

Using WhiteNoise with Django


http://django-rest-framework-json-api.readthedocs.io/en/stable/usage.html#working-with-polymorphic-resources