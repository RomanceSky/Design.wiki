Role
role = Role.objects.create(name_choices='anonymous', name='sky')

Address：
address = Address.objects.create(postalcode='邮编', country='国家', block='地区', street='街道', building='大楼名称', unit='门号', address='详细地址' )