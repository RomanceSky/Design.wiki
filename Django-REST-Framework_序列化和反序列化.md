```
        model = Order
        fields = ('order_code', 'total_amount', 'course', 'status', 'original_price', 'coupon', 'status_display',
                  'payment_method', 'reference', 'date', 'package')

    def get_status_display(self, obj):
        return obj.get_status_display()

    def get_coupon(self, obj):
        if obj.coupon_code:
            return CouponCodeSerializer(obj.coupon_code, read_only=True).data
        return ''


class ReceiptSerializer(serializers.ModelSerializer):
    course_title = serializers.SerializerMethodField()
    order = serializers.SerializerMethodField()
    user = serializers.SerializerMethodField()

    class Meta:
        model = Receipt
        fields = ('course_title', 'order', 'user')

    def get_course_title(self, obj):
        return obj.order.course.title

    def get_order(self, obj):
        order = obj.order
        return {'date': datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S'), 'invoice_number': obj.invoice_number,
                'ordered': order.date_created.strftime('%Y-%m-%d %H:%M:%S'), 'price': format(order.total_amount, '0,.2f'),
                'quantity': 1, 'amount': format(order.total_amount, '0,.2f'),
                'gst_amount': format(0.07 * order.total_amount, '0,.2f'),
                'total_amount': format(order.total_amount, '0,.2f'),
                }

    def get_user(self, obj):
        user = obj.order.user
        if not user.address:
            raise FileNotFoundError
        return {
            'name': user.first_name + ' ' + user.last_name, 'address': user.address, 'email': user.email
        }

    def get_attribute(self, instance):
        a = instance
        return instance

```