Filtering

REST框架的通用列表视图的默认行为是将整个queryset返回给模型管理器。通常，您将希望您的API限制queryset返回的项。

要筛选任何子类GenericAPIView的queryset，最简单的方法是覆盖.get_queryset()方法。

重写此方法允许您自定义视图以多种方式返回的queryset。

Filtering against the current user对当前用户进行过滤

