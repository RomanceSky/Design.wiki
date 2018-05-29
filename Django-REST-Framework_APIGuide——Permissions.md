Permissions

通过身份验证authentication和throttling，权限决定请求是否应该被授予或拒绝访问。

**权限检查总是在视图的开始处运行**，在允许其他代码进行之前。

权限检查通常会在请求中使用身份验证信息。

request.user and request.auth属性决定是否允许传入请求。

权限用于授予或拒绝对API的不同部分访问不同类型的用户。

最简单的权限是允许访问任何经过身份验证的用户，并且拒绝访问任何未经身份验证的用户。

这相当于REST框架中的IsAuthenticated类。

一种稍微不那么严格的权限是允许对经过身份验证的用户进行完全访问，但是允许对未经身份验证的用户进行只读访问。这对应于REST框架中IsAuthenticatedOrReadOnly类。

How permissions are determined
REST框架权限也支持对象级别的许可。——————实例

对象级别权限用于确定是否允许用户对特定对象执行操作，这通常是一个**模型实例**

当调用.get_object()时，对象级别权限由REST框架的通用视图运行。与视图级别的权限一样，也有例外。如果用户不被允许对给定对象采取行动，则将引发PermissionDenied异常。

如果您正在编写自己的视图并希望强制执行对象级别的权限，或者如果您在泛型视图上重写get_object方法，那么您将需要在您检索对象的时候，在视图上显式地调用.check_object_permissions(request, obj)方法。

这将提高PermissionDenied或NotAuthenticated异常，或者如果视图具有适当的权限，就返回。

例如:
get_queryset——Django中模型类的自定义管理器
REST framework 的通用列表视图的默认行为是从模型管理器返回整个查询集。通常你会希望 API 限制查询集返回的条目
筛选 GenericAPIView 子类的查询集的最简单方法是重写 .get_queryset() 方法。

重写此方法允许你以多种不同方式自定义视图返回的查询集。

[什么情况下需要自定义模型管理器](https://blog.csdn.net/enjolras_fuu/article/details/79871450)

（1）修改管理器返回的原始数据集 

（2）管理器类中添加额外的方法，帮我们操作模型类对应的数据表



