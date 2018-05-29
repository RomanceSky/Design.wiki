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