# app/code/Iknorns/eSunTwPayment

# app/design/fronted/Mrl/mrlporto/Magento_Checkout
## templates/success.phtml 

### retrieving the information of order

```
<?php /** Retrieving the order information to generate the payment link */ ?>
            <?php if ($block->getOrderId()):?>
            <?php $objectManager = \Magento\Framework\App\ObjectManager::getInstance();
                  $order_id   = $block->getOrderId();
                  ......
```

### click function for directing to payment servers
```
<script>
function gotopay() {
    var dv = "mobile";
    var go2pay_uri = "https://<<your payment host name>>/payment/go2pay.php?";
    if( !( /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent)) ) {
        dv="pc";
    }
    ...
```

# app/etc/i18n/

`Your order number is: %1.`

`Your order # is: <span>%1</span>.`

`Go to Payment Process`

`You can use these 3 ways to complete your order payment, as below:`

`Click [Go to Payment Process] Button.`

`The system already sent an order confirm e-mail with payment-link to you.`

`If you have came from any probelm. Welcome to contact <a href="mailto:service@mrliving.com.tw">service@mrliving.com.tw</a>, we will response to you ASAP.`

# app/design/frontend/Mrl/mrlporto/Magento_Sales/

### click payment for email

Payment Link Block:
`magento2ce/app/design/frontend/Mrl/mrlporto/Magento_Sales/templates/order_esun_payment_btn.phtml `

EMAIL Template:
`{{block class="Magento\Framework\View\Element\Template" name="order_esun_payment_btn" template="Magento_Sales::order_esun_payment_btn.phtml" increment_id=$order.increment_id area="frontend"}}`