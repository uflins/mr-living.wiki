# 描述
在 payment method 之前顯示 Bss 套件的電子發票選單。
# 修正內容
### 建立 html template 
/var/www/html/magento2ce/app/code/Bss/CheckoutCustomField/view/frontend/web/template/eInvoice-field.html
```<!--
/**
 * MR. LIVING Co.
 *
 * NOTICE OF LICENSE
 */
-->

<div class="eInvoice" style="padding-left: 15px;">
  <div class="field" style="display:none" name="paymentBeforemethods.bss_custom_field[invcc]">
    <label class="label" for="KRTEGX4">
        電子發票方式
    </label>
    ....
        
  </div>
</div>
```

### 加入從 jsLayout 的component checkout-custom-field-validator 加入template
/var/www/html/magento2ce/app/code/Bss/CheckoutCustomField/view/frontend/web/js/view/checkout-custom-field-validator.js
```
return Component.extend({
                defaults: {
                    template: 'Bss_CheckoutCustomField/eInvoice-field'
                }
            });
```

