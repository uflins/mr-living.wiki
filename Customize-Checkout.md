## Remove State/Region Input in Checkout Page
### app/code/Magento/Checkout/Block/Checkout/LayoutProcessor.php
<pre>
...
'region_id' => [
+   'visible' => false,
-   'component' => 'Magento_Ui/js/form/element/region',
    'config' => [
...
</pre>

### app/design/frontend/Mrl/mrlporto/Magento_Checkout/layout/override/base/checkout_index_index.xml
<pre>
...
<item name="region_id" xsi:type="array">
+   <item name="visible" xsi:type="boolean">false</item>
-   <item name="component" xsi:type="string">Magento_Ui/js/form/element/region</item>
<item name="config" xsi:type="array">
...
</pre>