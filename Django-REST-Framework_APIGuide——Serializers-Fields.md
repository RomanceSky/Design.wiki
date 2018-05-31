Serializers Fields

[图1](https://note.youdao.com/yws/res/32053/WEBRESOURCEb11919332d8c292fb067db1fb1ad8862)
[图2](https://note.youdao.com/yws/res/32055/WEBRESOURCEb7266284feae73e382387a70d242f709)

注意:序列化器字段在fields.py中声明，但是根据约定，您应该从rest_framework import serializer导入它们，并将字段以serializers.<FieldName>引用。

例如

StringRelatedField:字段类型

source:字段属性
```
    course = serializers.StringRelatedField(source='course.title')
    chapter = serializers.StringRelatedField(source='chapter.title')
    lesson = serializers.StringRelatedField(source='lesson.title')
```

# 开始运用

## # Custom fields

默认情况下，字段值被视为映射到对象上的属性。如果需要定制如何访问和设置字段值，需要覆盖.get_attribute()和/或.get_value()。


如果您想创建一个自定义字段，您需要子类化字段，然后覆盖.to_representation()和.to_internal_value()方法中的一个或两个。

这两个方法用于在初始数据类型和原始的可序列化数据类型之间进行转换。

原始数据类型通常是数字、字符串、布尔值、日期/时间/日期时间或无。

它们也可以是仅包含其他原始对象的任何列表或类似于dictionary的对象。

可能支持其他类型，这取决于您使用的渲染器。

**调用.to_representation()方法将初始数据类型转换为原始的、可序列化的数据类型。**

**调用to_internal_value()方法将原始数据类型恢复到其内部python表示中。**

这个方法应该引发一个serializers.ValidationError如果数据无效，验证错误。

注意版本2中出现的WritableField类已不复存在。

如果字段支持数据输入，则应该子类化字段并重写to_internal_value()。

```
访问http://127.0.0.1:8000/ips/
from django.contrib.auth.models import User, Group
from rest_framework import serializers
from accounts.models import Ip


class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ('url', 'username', 'email', 'groups', 'user')


class GroupSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = Group
        fields = ('url', 'name')


class IpSerializer(serializers.HyperlinkedModelSerializer):
    #SerializerMethodField（）： Serialization and deserialization
    group = serializers.SerializerMethodField()
    user = serializers.SerializerMethodField()
    class Meta:
        model = Ip
        fields = ('user',  'ip_addr', 'group')

    def get_group(self, obj):
        group = obj.group
        print(group.url)
        return{'url': group.url,
               'name': group.name,
              }

    def get_user(self, obj):
        user = obj.user
        if user:
            print(1)
        return {
            'name': user.name + ' ' + 'hello'
        }
    def get_attribute(self, instance):
        a = instance
        print(a)
        return instance
结果是
1
[
    {
        "user": {
            "name": "jun hello"
        },
        "ip_addr": "12.12.3.4",
        "group": {
            "url": "http://www.baidu.com",
            "name": "jun"
        }
    }
]
```