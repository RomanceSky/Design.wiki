python-dotenv获取环境变量
```
1、安装python-dotenv
2、创建.env文件
HOMEPAGE_DOMAIN='www.myjun.top'
3、settings.py中添加
from dotenv import load_dotenv
load_dotenv()
from pathlib import Path  # python3 only
env_path = Path('.') / '.env'
load_dotenv(dotenv_path=env_path)
```
视图中获取
```
import os
class UserViewSet(viewsets.ModelViewSet):
    """
    This viewset automatically provides `list` and `detail` actions.
    """
    queryset = MyUsers.objects.all()
    serializer_class = MyUsersSerializer


    def retrieve(self, request, *args, **kwargs):
        print(self.kwargs['id'])
        myusers = get_object_or_404(self.get_queryset(), id=kwargs['id'])
        name = MyUsers.objects.get(id=kwargs['id'])
        print(name.id)
        serializer = MyUsersSerializer(myusers)
        # return Response(dict(data=(serializer.data), name=name.name.upper()))
        api = request.get_host() + '/api/v1/accounts/{}'.format(kwargs['id'])
        print(type(api))
        print(type(MyUsersSerializer(instance=name)))

        print(os.getenv('HOMEPAGE_DOMAIN'))
        url = 'http://' + os.environ.get('HOMEPAGE_DOMAIN') + api
        print(type(url))
        return HttpResponseRedirect(url)
        # return Response(MyUsersSerializer(instance=name).data)
结果
5
5
<class 'str'>
<class 'accounts.serializers.MyUsersSerializer'>
www.myjun.top
<class 'str'>
当print(type(url))改为print(url)
5
5
<class 'str'>
<class 'accounts.serializers.MyUsersSerializer'>
www.myjun.top
http://www.myjun.top127.0.0.1:8000/api/v1/accounts/5
[29/May/2018 07:02:36] "GET /api/v1/accounts/5/users/1/ HTTP/1.1" 302 0

```