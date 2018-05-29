1、ERRORS:
purchase.Purchase.purchasername: (fields.E300) Field defines a relation with model 'MyUsers', which is either not installed, or is abstract.
purchase.Purchase.purchasername: (fields.E307) The field purchase.Purchase.purchasername was declared with a lazy reference to 'purchase.myusers', but app 'purchase' doesn't provide model 'myusers'.
答：使用自定义的user模型，需要在settings.py中设置 AUTH_USER_MODEL = 'accounts.MyUsers'
，模型中设置REQUIRED_FIELDS = ('user',)
AttributeError: type object 'MyUsers' has no attribute 'USERNAME_FIELD'
    USERNAME_FIELD = ('name')
