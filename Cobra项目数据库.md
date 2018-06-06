Role
role = Role.objects.create(name='MEMBERSHIP')
```
ValueError: invalid literal for int() with base 10: 'admin'
>>> role = Role.objects.create(name=1)
(0.006) INSERT INTO "app01_role" ("name") VALUES (1) RETURNING "app01_role"."id"; args=(1,)
>>> 
```
Address：
address = Address.objects.create(postalcode='邮编', country='国家', block='地区', street='街道', building='大楼名称', unit='门号', address='详细地址' )