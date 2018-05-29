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
```
def get_object(self):
    obj = get_object_or_404(self.get_queryset(), pk=self.kwargs["pk"])
    self.check_object_permissions(self.request, obj)
    return obj

```

这将提高PermissionDenied或NotAuthenticated异常，或者如果视图具有适当的权限，就返回。

例如:
get_queryset——Django中模型类的自定义管理器
REST framework 的通用列表视图的默认行为是从模型管理器返回整个查询集。通常你会希望 API 限制查询集返回的条目
筛选 GenericAPIView 子类的查询集的最简单方法是重写 .get_queryset() 方法。

重写此方法允许你以多种不同方式自定义视图返回的查询集。

[什么情况下需要自定义模型管理器](https://blog.csdn.net/enjolras_fuu/article/details/79871450)

（1）修改管理器返回的原始数据集 

（2）管理器类中添加额外的方法，帮我们操作模型类对应的数据表

Limitations of object level permissions
由于性能原因，在返回一个对象列表时，泛型视图不会自动将对象级别的权限应用到queryset中的每个实例。

通常，当您使用对象级别的权限时，您还需要适当地**过滤queryset**，以确保用户只对允许查看的实例有可见性。

Setting the permission policy
您还可以使用APIView类的视图，在每个视图或每个视图的基础上设置身份验证策略。
设置身份验证策略的两种方法：
第一种：
using the APIView class-based views.
```
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework.views import APIView

class ExampleView(APIView):
    permission_classes = (IsAuthenticated,)

    def get(self, request, format=None):
        content = {
            'status': 'request was permitted'
        }
        return Response(content)
```
第二种
 using the @api_view decorator with function based views.
```
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response

@api_view(['GET'])
@permission_classes((IsAuthenticated, ))
def example_view(request, format=None):
    content = {
        'status': 'request was permitted'
    }
    return Response(content)
```
注意:当您通过类属性或decorator设置新的权限类时，您将告诉视图忽略设置中设置的默认列表 settings.py文件。
[图](https://note.youdao.com/yws/res/32049/WEBRESOURCEf464f5cf41207daa9588e734dd4aa863)

这个权限级别连接到Django的标准django.contrib.auth model permissions权限。

此权限必须只应用于具有.queryset属性集的视图。

只有在用户**经过身份验证并具有相应的模型权限**时，才会授予授权。

POST请求要求用户在模型上有添加权限。

PUT和PATCH请求要求用户在模型上拥有更改权限。

删除请求要求用户在模型上拥有删除权限。

还可以重写默认行为以支持自定义模型权限。

例如，您可能想要包含一个获取请求的视图模型权限。

要使用**自定义模型权限**，请覆盖DjangoModelPermissions并设置.perms_map属性

Using with views that do not include a queryset attribute.
如果您使用这个权限，使用一个覆盖了get_queryset()方法的视图，那么视图上可能不会有一个queryset属性。

在本例中，我们建议使用sentinel queryset标记视图，以便该类可以确定所需的权限。例如:

```
queryset = User.objects.none()  # Required for DjangoModelPermissions
```
DjangoModelPermissionsOrAnonReadOnly

DjangoObjectPermissions
这个权限类连接到Django的标准对象权限框架，允许对模型进行每个对象的权限。

为了使用这个权限类，您还需要添加一个支持对象级权限的权限后端，比如django-guardian。

和DjangoModelPermissions一样，这个权限只能应用于具有.queryset属性或.get_queryset()方法的视图。只有当用户经过身份验证并具有相关的每个对象权限和相应的模型权限时，才会授予授权。

POST请求要求用户在模型实例上拥有add权限。
PUT和PATCH请求要求用户在模型实例上拥有更改权限。
删除请求要求用户在模型实例上拥有删除权限。
注意，DjangoObjectPermissions不需要django-guardian包，并且应该支持其他对象级别的支持。

与DjangoModelPermissions一样，您可以通过覆盖DjangoObjectPermissions并设置.perms_map属性来使用自定义模型权限。详细信息请参考源代码。

注意:如果您需要GET、HEAD和OPTIONS请求的对象级别视图权限，您还需要考虑添加DjangoObjectPermissionsFilter类，以确保列表端点只返回结果，包括用户拥有适当的视图权限的对象。

Custom permissions

要实现自定义权限，请重写BasePermission并实现以下方法中的任何一种或两种方法:
.has_permission(self, request, view)
.has_object_permission(self, request, view, obj)

如果请求应该被授予访问权限，那么该方法应该返回True，否则将返回False。

如果您需要测试一个请求是读操作还是写操作，那么您应该检查请求方法与常量SAFE_METHODS，这是一个包含“GET”、“OPTIONS”和“HEAD”的元组。例如:
```
if request.method in permissions.SAFE_METHODS:
    # Check permissions for read-only request
else:
    # Check permissions for write request
```

注意:
只有当viewlevel has_permission检查已经通过时，实例级has_object_permission方法才会被调用。
还要注意，为了运行实例级检查，视图代码应该显式地调用.check_object_permissions(request, obj)。
如果您使用的是通用视图，那么默认情况下将为您处理。(基于功能的视图将需要显式地检查对象权限，从而提高对失败的PermissionDenied。)

如果测试失败，自定义权限将会引发一个PermissionDenied的异常。
要更改与异常相关的错误消息，请直接在您的自定义权限上实现message属性。
否则将使用PermissionDenied中的default_detail属性。
```
from rest_framework import permissions

class CustomerAccessPermission(permissions.BasePermission):
    message = 'Adding customers not allowed.'

    def has_permission(self, request, view):
...
```
Examples
下面是一个权限类的示例，该权限类检查传入请求的IP地址是否在黑名单上，如果IP被列入黑名单，则拒绝请求。

除了全局权限之外，还可以对所有传入请求进行运行，也可以创建对象级权限，这些权限**只针对影响特定对象实例的操作**。
例如:


注意，泛型视图将检查适当的对象级别权限，但如果您正在编写自己的自定义视图，则需要确保**检查对象级别权限检查自己**。

你可以通过称呼自己来做到这一点。

一旦有了对象实例，就从self.check_object_permissions(request, obj)视图中获取。

如果任何对象级别的权限检查失败，这个调用将会引发一个适当的APIException，否则就会返回。

还要注意，泛型视图只会检查检索单个模型实例的视图的对象级权限。

如果您需要对列表视图进行对象级过滤，则需要分别对queryset进行筛选。


除了全局权限之外，还可以对所有传入请求进行运行，也可以创建对象级权限，这些权限只针对影响特定对象实例的操作。
例如:

对象级权限只允许对象的owner所有者编辑它。
假设模型实例具有"owner"属性。


注意，泛型视图将检查适当的对象级别权限，但如果您正在编写自己的自定义视图，则需要确保检查对象级别权限检查自己。你可以通过称呼自己来做到这一点。

一旦有了对象实例，就从视图中获取self.check_object_permissions(request, obj)。

如果任何对象级别的权限检查失败，这个调用将会引发一个适当的APIException，否则就会返回。

还要注意，泛型视图只会检查检索单个模型实例的视图的对象级权限。

如果您需要对列表视图进行对象级过滤，则需要分别对queryset进行筛选。


