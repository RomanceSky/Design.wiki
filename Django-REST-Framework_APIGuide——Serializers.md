```
【转
https://blog.csdn.net/YangHeng816/article/details/78534186
POST 请求---------> 反序列化过程------->

deserializer: Json → native datatype【data = JSONParser().parse(BytesIO(content))】 →  isntance【serializer = SnippetSerializer(data=data)
 serializer.is_valid()# True serializer.save()】

GET 请求 ----------> 序列化过程---------->

serilization : isntance(django 模型实例) → native datatype（python 原生数据类型）【serializer.data】 → Json【JSONRenderer().render(serializer.data)】，将model实例的转为json格式response出去。

从REST的设计原则看，它实际上是为了满足客户端的需求，现在的web后端与客户端（ios/android）打交道的多，这样的格式化response更便于它们解析。换句话说就是：将response打包成某种格式（如JSON)的东西。
】
```

序列化（Serializer）

```

序列化（Serializer）是 DRF 的核心概念，提供了数据的验证和渲染功能，其工作方式类似越 Django Form，当然也提供了对应 ModelForm 的 ModelSerializer。 和 Django Form 类似，Serializer 也是基于 Field 进行字段验证，Field 类都来自于 rest_framework.fields。


Serializer 的主要工作是将 Python 数据结构序列化为其它格式（XML／JSON 等等）。

序列化之后的数据保存在 serializer.data 中的，可以使用 SomeRenderer().render(serializer.data) 将其序列化为字符串对象作为 Response body 返回。


from django.contrib.auth.models import User, Group
from rest_framework import serializers
from accounts.models import Ip
from rest_framework.response import Response

from datetime import datetime
from rest_framework.renderers import JSONRenderer
from rest_framework.fields import Field
class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('url', 'name', 'fields')
    fields =Field()
    def save(self, validated_data):
        # save your data here
        return saved_data

    def update(self,instance, validated_data):
        # update your instance
        return instance

反序列化



```
2、序列化
```
声明一个序列化器：可以使用它来序列化和反序列化与Comment对象相应的数据。
序列化对象
     用CommentSerializer去序列化一个comment或comment列表
序列化之后的数据保存在 serializer.data 中的，可以使用 SomeRenderer().render(serializer.data) 将其序列化为字符串对象作为 Response body 返回。
```
```

class Comment(object):
    def __init__(self, email, content, created=None):
        self.email = email
        self.content = content
        self.created = created or datetime.now()
声明一个序列化器，我们可以使用它来序列化和反序列化与Comment对象相应的数据。

声明一个序列化器看起来非常像声明一个form
class CommentSerializer(serializers.Serializer):
    email = serializers.EmailField()
    content = serializers.CharField(max_length=200)
    created = serializers.DateTimeField()

comment = Comment('1111@qq.com', content='foo bar')
serializer = CommentSerializer(comment)
s = serializer.data
print(s)
# result:{'email': '1111@qq.com', 'content': 'foo bar', 'created': '2018-05-31T15:19:01.805815Z'}
json = JSONRenderer().render(s)
print(json)
终端打印结果
# result
# {'email': '1111@qq.com', 'content': 'foo bar', 'created': '2018-05-31T15:21:44.035765Z'}
# b'{"email":"1111@qq.com","content":"foo bar","created":"2018-05-31T15:21:44.035765Z"}'
#
```
反序列化对象
```
from rest_framework.renderers import  JSONRenderer
from rest_framework.parsers import JSONParser
from django.utils.six import BytesIO

class Comment(object):
    def __init__(self, email, content, created=None):
        self.email = email
        self.content = content
        self.created = created or datetime.now()

class CommentSerializer(serializers.Serializer):
    email = serializers.EmailField()
    content = serializers.CharField(max_length=200)
    created = serializers.DateTimeField()

comment = Comment('1111@qq.com', content='foo bar')
serializer = CommentSerializer(comment)
s = serializer.data
json = JSONRenderer().render(s)

stream = BytesIO(json)
data = JSONParser().parse(stream)
print(data)
serializer = CommentSerializer(data=data)
serializer.is_valid() # 将这些原生数据类型恢复到已验证数据的字典中
k = serializer.validated_data
print(k)
# result
# {'email': '1111@qq.com', 'content': 'foo bar', 'created': '2018-06-01T02:31:54.901793Z'}
# OrderedDict([('email', '1111@qq.com'), ('content', 'foo bar'),
# ('created', datetime.datetime(2018, 6, 1, 2, 31, 54, 901793, tzinfo=<UTC>))])
```
将一个流解析为Python原生的数据类型——将这些原生数据类型恢复到已验证数据的字典中
反序列化时应该先运行 serializer.is_valid() 判断数据是否合法，serializer.is_valid(raise_exception=True) 会直接返回 400 信息。

**保存实例**
如果我们希望能够返回基于验证数据的完整对象实例，我们需要实现其中一个或全部实现.create()和update()方法。例如：




3、序列化的方法
StringMethodField()

总结：

我对序列化的理解

将复杂的数据类型（模型实例和查询集）——转换为本地的Python数据类型（即可以被渲染为JSON等格式的数据类型）