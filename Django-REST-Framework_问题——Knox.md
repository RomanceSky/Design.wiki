关于rest设置登录成功但是无法显示登录信息
或者跳转到其他app下的原因
settings.py中设置了    
# 'DEFAULT_AUTHENTICATION_CLASSES': ('knox.auth.TokenAuthentication',),

```
from django.conf.urls import url, include
from rest_framework import routers
from accounts import views

router = routers.DefaultRouter()
router.register(r'users', views.UserViewSet)
router.register(r'groups', views.GroupViewSet)

# 使用自动URL路由连接我们的API。
# 另外，我们还包括支持浏览器浏览API的登录URL。
urlpatterns = [
    url(r'^', include(router.urls)),
    url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))
]
```