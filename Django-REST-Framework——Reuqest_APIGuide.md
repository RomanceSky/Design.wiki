这种是get返回的response的数据
```
[
    {
        "id": 5,
        "name": "jun",
        "highlight": "http://127.0.0.1:8000/api/v1/accounts/myusers/5/highlight/",
        "email": "1171029921@qq.com",
        "url": "http://www.baidu.com",
        "groups": "第一个群组"
    },
```
request.data则是表单输入的数据
注意request和response请求

代码
```
views.py
from accounts.permissions import IsOwnerOrReadOnly
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework.reverse import reverse
from rest_framework import renderers
from rest_framework.response import Response
from accounts.serializers import MyUsersSerializer, GroupSerializer
from accounts.models import MyUsers, Group
from rest_framework.decorators import action
from rest_framework.response import Response

permission_classes = (permissions.IsAuthenticatedOrReadOnly,
                      IsOwnerOrReadOnly
                            )

class UserViewSet(viewsets.ModelViewSet):
    """
    This viewset automatically provides `list` and `detail` actions.
    """
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer


    def create(self, request, *args, **kwargs):
        user_id = request.query_params.get('name')
        print(dict(name=user_id))
        # print(user_id)
        # name = MyUsers.objects.get(name=user_id)
        print(request.data)
        # myusers = MyUsers.objects.create(name=user_id, url=)
        return Response({'1':request.data.get('name'), '2': request.data.get('url')})


# Creating an endpoint for the highlighted snippets
class MyUsersHighlight(generics.GenericAPIView):
    queryset = MyUsers.objects.all()
    renderer_classes = (renderers.StaticHTMLRenderer,)

    def get(self, request, *args, **kwargs):
        # print(request.query_params(id))
        # print(request.get(id))
        myusers = self.get_object()
        print(myusers)
        # return Response(myusers.highligted)
        return response('xixi')


@api_view(['GET'])
def api_root(request, format=None):
    return Response({
        'MyUsers': reverse('accounts:myusers', args=(1,),request=request, format=format),
        # 'Group': reverse('')
    })


class GroupViewSet(viewsets.ModelViewSet):
    queryset = Group.objects.all()
    serializer_class = GroupSerializer

    def perform_create(self, serializer):
        serializer.save()

urls.py
from django.conf.urls import url, include
import accounts.views
from rest_framework.routers import DefaultRouter
from rest_framework import routers
from rest_framework.urlpatterns import format_suffix_patterns
from accounts import views
from rest_framework import renderers
from rest_framework.schemas import get_schema_view

schema_view = get_schema_view(title='Pastebin API')

app_name = "accounts"

accounts_router = DefaultRouter()
accounts_router.register(r'users', accounts.views.UserViewSet,
                 base_name='user')
accounts_router.register(r'groups', accounts.views.GroupViewSet)

# Wire up our API using automatic URL routing.
# Additionally, we include login URLS for the browsable API.
urlpatterns = accounts_router.urls

urlpatterns = [
    url(r'^schema/$', schema_view),
    url(r'^$', views.api_root),
#    url(r'^myusers/(?P<pk>[0-9]+)/highlight/$', views.MyUsersHighlight.as_view(), name='myusers'),
    url(r'^', include(accounts_router.urls)),
]
 serializers.py
from rest_framework import serializers
from rest_framework import status

from accounts.models import MyUsers, Group

class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('id', 'url', 'name')

class MyUsersSerializer(serializers.HyperlinkedModelSerializer):
    # myusers = serializers.PrimaryKeyRelatedField(read_only=True)
    myusers = serializers.StringRelatedField(source='groups.name')
    # highlight = serializers.HyperlinkedIdentityField(view_name='accounts:myusers', format='html'
    groups = serializers.PrimaryKeyRelatedField(
        queryset=Group.objects.all()
    )

    class Meta:
        model = MyUsers
        fields = ('id', 'name', 'email', 'url', 'groups', 'myusers')
models.py
from django.db import models

# Create your models here.

class MyUsers(models.Model):
    groups = models.ForeignKey(
        'Group',
        null=False,
        blank=False,
        related_name='myusers',
        on_delete=models.CASCADE
    )
    name = models.CharField(
            null=False,
            blank=False,
            max_length=125,
    )
    email = models.EmailField(
            null=False,
            blank=False,
            max_length=125,
    )

    url = models.URLField(
            null=False,
            blank=True,
            max_length=125,
    )


class Group(models.Model):
    name = models.CharField(
            null=False,
            blank=False,
            max_length=125,
    )

    url = models.URLField(
            null=False,
            blank=True,
            max_length=125,
    )

```

get请求——list——response——request.query_params.get('url中的数据')，get请求数据是写在url中的
测试结果

[图1](https://note.youdao.com/yws/res/32038/WEBRESOURCE5d06820c22081623783372ea04033d9a)
[图2](https://note.youdao.com/yws/res/32040/WEBRESOURCEb97d6797dd1e7f5e48dc2aca8c1ae9e7)
[图](https://note.youdao.com/yws/res/32040/WEBRESOURCEb97d6797dd1e7f5e48dc2aca8c1ae9e7)

post请求，表单输入数据——create方法——request(request.data.get('获取表单输入的数据如name'))
[图3](https://note.youdao.com/yws/res/32042/WEBRESOURCEe20581d2347f1c95e079701dd900d6fe)
[图4](https://note.youdao.com/yws/res/32043/WEBRESOURCE01142b27afc72ed1af187763157b7a0a)

可以看到post请求时，返回的字典{name:'None'}

因为
```    
user_id = request.query_params.get('name')
print(dict(name=user_id))

获取的是get请求url中的数据，post请求时涉及到的只是表单的数据
```