## Remove State/Region,Postcode in Cart Summary, Add City Selection
### app/code/Magento/Checkout/Block/Cart/LayoutProcessor.php 
```
 ...
 'city' => [
-               'visible' => $this->isCityActive(),
+               'visible' => true,
+               'formElement' => 'select',
                'label' => __('City'),
+               'options' => 
+                         array(
+                             array('value' => '1', 'label' => 'The label for option 1'),
+                             array('value' => '2', 'label' => 'The label for option 2'),
+                             array('value' => '3', 'label' => 'The label for option 3')
+                             // ... etc ...
+                ),
                'value' =>  null
            ],
 ...
 'region_id' => [
-               'visible' => true,
+               'visible' => false,
                'formElement' => 'select',
 ...
 'postcode' => [
-               'visible' => true,
+               'visible' => false,
                'formElement' => 'input',
 ...
```



## Remove State/Region Input in Checkout Page
### app/code/Magento/Checkout/Block/Checkout/LayoutProcessor.php
```
 ...
 'region_id' => [
+   'visible' => false,
-   'component' => 'Magento_Ui/js/form/element/region',
    'config' => [
 ...
```

### app/design/frontend/Mrl/mrlporto/Magento_Checkout/layout/override/base/checkout_index_index.xml
```
 ...
 <item name="region_id" xsi:type="array">
+   <item name="visible" xsi:type="boolean">false</item>
-   <item name="component" xsi:type="string">Magento_Ui/js/form/element/region</item>
 <item name="config" xsi:type="array">
 ...
```

