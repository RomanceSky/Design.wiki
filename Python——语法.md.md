https://github.com/encode/django-rest-framework/blob/master/rest_framework/serializers.py#L73
```
        @classmethod
        def many_init(cls, *args, **kwargs):
            kwargs['child'] = cls()
            return CustomListSerializer(*args, **kwargs)
        """
        allow_empty = kwargs.pop('allow_empty', None)
        child_serializer = cls(*args, **kwargs)
        list_kwargs = {
            'child': child_serializer,
        }
```
[__new__方法](https://www.jianshu.com/p/c134251a3a84)
[谷歌图书](https://books.google.co.uk/books?id=dYloCgAAQBAJ&pg=PA319&lpg=PA319&dq=kwargs%5B%27child%27%5D+%3D+cls()&source=bl&ots=Z4318kR70S&sig=CiuM2rAQcAC8p6UTTmDsZn221BI&hl=zh-CN&sa=X#v=onepage&q=kwargs%5B'child'%5D%20%3D%20cls()&f=false)

完整代码:
```
serializers.py
"""
class Comment(object):
    def __init__(self, email, content, created=None):
        self.email = email
        self.content = content
        self.created = created or datetime.now()
"""
# Parent

class CommentListSerializer(serializers.ListSerializer):

    class Meta:
        model=Comment
        fields = ('email', 'content', 'created', 'user', 'groups')

    @classmethod
    def many_init(cls, *args, **kwargs):
        # 实例化子序列化器类。
        kwargs['child'] = cls()
        # 实例化列表序列化父类
        return CommentListSerializer(*args, **kwargs)

    def create(self, validated_data):
        s = [Comment(**item) for item in validated_data]
        print(s)
        # result
        # s=()
        return Comment.objects.bulk_create(s)



# Child
class CommentSerializer(serializers.Serializer):
    email = serializers.EmailField()
    content = serializers.CharField(max_length=200)
    created = serializers.DateTimeField()
    user = serializers.PrimaryKeyRelatedField(
        queryset=MyUsers.objects.all()
    )
    # groups = serializers.PrimaryKeyRelatedField(
    #     queryset=MyUsers.objects.all()
    # )
    # ip = IpSerializer
    # groups = GroupSerializer
    # #
    # # Field level validation
    # def validated_email(self, value):
    #     """Validate a single email."""
    #     if not value:
    #         return False
    #     # Check the regex, using the validate_email from django.
    #     try:
    #         django_validate_email(value)
    #     except ValidationError:
    #         return False
    #     else:
    #         # Check with the disposable list.
    #         try:
    #             validate_disposable_email(value)
    #         except ValidationError:
    #             return False
    #         else:
    #             return True

    # # Object level validation
    # def validate(self, value):
    #     """
    #     Check that the email is before the content
    #     """
    #     if value['email'] > value['content']:
    #         raise serializers.ValidationError("email must occur after content")
    #     return value
    # # result
    # # {
    # #     "non_field_errors": [
    # #         "email must occur after content"
    # #     ]
    # # }


    class Meta:
        model=Comment
        fields = ('email', 'content', 'created', 'user')

    # class Meta:
    #     list_serializer_class = CommentListSerializer


    def create(self, validated_data):
        ip_data = validated_data.pop('ip')
        comment = Comment.objects.create(**validated_data)
        Ip.objects.create(comment=comment, **ip_data)
        return Comment.objects.create(**validated_data)
    

    def update(self, instance, validated_data):
        instance.email = validated_data.get('email', instance.email)
        instance.content = validated_data.get('content', instance.content)
        instance.created = validated_data.get('created', instance.created)
        instance.save()
        return instance
models.py
from django.db import models

# Create your models here.
from django.contrib.auth.models import AbstractBaseUser

from rest_framework import serializers
from django.utils.translation import ugettext_lazy as _
from django.contrib.postgres.fields import JSONField
from django.utils.timezone import now
import datetime

class MyUsers(models.Model):
    #REQUIRED_FIELDS = ('name',)
    #USERNAME_FIELD = ('name')
    groups = models.ForeignKey(
        'Groups',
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


class Groups(models.Model):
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

class Ip(models.Model):
    user = models.ForeignKey(
        'MyUsers',
        null=False,
        blank=False,
        related_name='ips',
        on_delete=models.CASCADE
    )
    group = models.ForeignKey(
        'Groups',
        null=False,
        blank=False,
        related_name='ips',
        on_delete=models.CASCADE
    )
    comment = models.ForeignKey(
        'Comment',
        null=False,
        blank=False,
        related_name='ips',
        on_delete=models.CASCADE
    )
    ip_addr = models.GenericIPAddressField(
        blank=False,
        null=False,
    )


class Comment(models.Model):
    email = models.EmailField(
        null=False,
        blank=False,
        max_length=125,
    )
    content = models.CharField(
        null=False,
        blank=False,
        max_length=200,
    )

    created = models.DateTimeField(
        help_text=_('date'),
        auto_now_add=True
    )

    user = models.ForeignKey(
        'MyUsers',
        null=False,
        blank=False,
        related_name='comments',
        on_delete=models.CASCADE
    )

class Admire(models.Model):
    PAYPAL, BANK_TRANSFER = range(2)
    WAITING, PENDING, SUCCEED, FAILED = range(4)

    PAYMENT_METHOD = (
        (PAYPAL, 'paypal'),
        (BANK_TRANSFER, 'Bank Account'),
    )

    STATUS = (
        (WAITING, 'Waiting Payment'),
        (PENDING, 'Pending'),
        (SUCCEED, 'Succeed'),
        (FAILED, 'Failed')
    )


    payment_method = models.PositiveSmallIntegerField(
        choices=PAYMENT_METHOD,
        default=None,
        null=True
    )

    status = models.PositiveSmallIntegerField(
        choices=STATUS,
        default=WAITING,
    )


    total_amount = models.FloatField(
        _('total_amount'),
        max_length=50,
        default=0.00
    )

    original_article = JSONField(
        null=True
    )

    expired_at = models.DateTimeField(
        default=now() + datetime.timedelta(days=7)
    )


    user = models.ForeignKey(
        'MyUsers',
        null=False,
        blank=False,
        related_name='admires',
        on_delete=models.CASCADE
    )
views.py



class CommentViewSet(viewsets.ModelViewSet):

    queryset = Comment.objects.all()
    serializer_class = CommentSerializer
    # serializer_class = CommentListSerializer


    def create(self, request, *args, **kwargs):
        serializer = CommentSerializer(data=request.data, many=True)
        # json = JSONRenderer().render(serializer)
        # stream = BytesIO(json)
        # data = JSONParser().parse(stream)
        # print(serializer)
        # # result
        # < QueryDict: {'username': ['charolim11']} >
        # CommentSerializer(data= < QueryDict: {'username': ['charolim11']} >):
        # email = EmailField()
        # content = CharField(max_length=200)
        # created = DateTimeField()

        if serializer.is_valid(raise_exception=True):# 如果数据无效就返回400响应
            # comment = serializer.save(user=request.user)
            comment = serializer.save()

            # print(comment)
            # CommentSerializer(data={}):
            # email = EmailField()
            # content = CharField(max_length=200)
            # created = DateTimeField()

        # upon is serializer, down is deserializer
        return Response(serializer.data)

urls.py
# """Floral URL Configuration
#
# The `urlpatterns` list routes URLs to views. For more information please see:
#     https://docs.djangoproject.com/en/2.0/topics/http/urls/
# Examples:
# Function views
#     1. Add an import:  from my_app import views
#     2. Add a URL to urlpatterns:  path('', views.home, name='home')
# Class-based views
#     1. Add an import:  from other_app.views import Home
#     2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')
# Including another URLconf
#     1. Import the include() function: from django.urls import include, path
#     2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))
# """
# from django.contrib import admin
# from django.urls import path
# from django.conf.urls import include, url
# from rest_framework.documentation import include_docs_urls
# from django.conf.urls import url, include
#
# # router.register(r'groups', views.GroupViewSet)
#
# # URL Patterns
# urlpatterns = [
#     # url(r'api/auth/', include('knox.urls')),
#     # path('admin/', admin.site.urls),
#     url(r'^docs/', include_docs_urls(title='My API title',  public=False)),
#     url(r'^api/v1/accounts/', include('accounts.urls', namespace='accounts')),
#     url(r'^auth/', include('rest_framework.urls',
#                                namespace='rest_framework')),
#
#
# ]
from django.conf.urls import url, include
from rest_framework import routers
from accounts import views

router = routers.DefaultRouter()
router.register(r'users', views.UserViewSet)
router.register(r'groups', views.GroupViewSet)
router.register(r'ips', views.IpViewSet)
router.register(r'comments', views.CommentViewSet)
router.register(r'admires', views.AdmireViewSet)
router.register(r'createusers', views.CreateUserViewSet)


# 使用自动URL路由连接我们的API。
# 另外，我们还包括支持浏览器浏览API的登录URL。
urlpatterns = [
    url(r'api/auth/', include('knox.urls')),
    url(r'^', include(router.urls)),
    # url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))
]



```
