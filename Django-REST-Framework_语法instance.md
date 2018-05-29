1、'dict' object has no attribute 'upper'
```
queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer
    def retrieve(self, request, *args, **kwargs):
        print(kwargs['id'])
        myusers = get_object_or_404(self.get_queryset(), id=kwargs['id'])
        serializer = MyUsersSerializer(myusers)
        return Response(dict(serializer.data).upper())
return Response(dict(serializer.data).upper())
改为
return Response(dict((serializer.data).upper()))
'ReturnDict' object has no attribute 'upper'
return Response(dict((serializer.data), name.name.upper()))
TypeError: dict expected at most 1 arguments, got 2
return Response(dict((serializer.data), name.upper()))
AttributeError: 'MyUsers' object has no attribute 'upper'
```
正确的：
```

class UserViewSet(viewsets.ModelViewSet):
    """
    This viewset automatically provides `list` and `detail` actions.
    """
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer
    def retrieve(self, request, *args, **kwargs):
        print(kwargs['id'])
        myusers = get_object_or_404(self.get_queryset(), id=kwargs['id'])
        name = MyUsers.objects.get(id=kwargs['id'])
        serializer = MyUsersSerializer(myusers)
        return Response(dict(data=(serializer.data), name=name.name.upper()))
访问url
http://127.0.0.1:8000/api/v1/accounts/5/users/1
结果

{
    "data": {
        "id": 5,
        "name": "jun",
        "email": "1171029921@qq.com",
        "url": "http://www.baidu.com",
        "groups": 1,
        "myusers": "第一个群组"
    },
    "name": "JUN"
}
```
进一步语法分析之instance
```

class UserViewSet(viewsets.ModelViewSet):
    """
    This viewset automatically provides `list` and `detail` actions.
    """
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer
    def retrieve(self, request, *args, **kwargs):
        print(kwargs['id'])
        myusers = get_object_or_404(self.get_queryset(), id=kwargs['id'])
        name = MyUsers.objects.get(id=kwargs['id'])
        serializer = MyUsersSerializer(myusers)
        # return Response(dict(data=(serializer.data), name=name.name.upper()))
        print(type(MyUsersSerializer(instance=name)))
        return Response(MyUsersSerializer(instance=name).data)
```
访问url
http://127.0.0.1:8000/api/v1/accounts/5/users/1
结果
```
5
<class 'accounts.serializers.MyUsersSerializer'>
{
    "id": 5,
    "name": "jun",
    "email": "1171029921@qq.com",
    "url": "http://www.baidu.com",
    "groups": 1,
    "myusers": "第一个群组"
}

```

