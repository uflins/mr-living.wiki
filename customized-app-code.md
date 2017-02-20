## Modified price decimal format on back-end store
* Detail: magento v2.0.6; porto theme;
* Issue: The price format still has no perfect config for different currency. The hard code modified is necessary.
* Solve: <br/>_app/code/Magento/Directory/Model/Currency.php_
<pre>...$this->formatPrecision($price, 2, $options, $inclu...</pre>
to
<pre>...$this->formatPrecision($price, 0, $options, $inclu...</pre>

## Add a suffix string on price front store
* Detail: magento v2.0.6; porto theme;
* Issue: We want to user to know the price on default is the lowest price between SKUs for this product.
* Solve: <br /> _app/code/Magento/Catalog/view/base/templates/product/price/amount/default.phtml_
<pre>...$block->formatCurrency($block->getDisplayValue(), (bool)$block->getIncludeContainer()) ?>... </pre>
to 
<pre>...$block->formatCurrency($block->getDisplayValue(), (bool)$block->getIncludeContainer()).'<span> 起</span>' ?>... </pre>


## Magento 2.0.x Bug Fixed for Country dropdown List filtering in Cart Summary
* Detail: The drop down List shows all countries in Cart Summary. 
* Issue: General country selection in Config doesn't work.
* Solve: <br />  app/code/Magento/Checkout/Block/Cart/LayoutProcessor.php
<br /> Line 88 
<pre>'options' => $this->countryCollection->load()->toOptionArray(),
</pre>
to
<br /> Line 88 
<pre>'options' => $this->countryCollection->loadByStore()->toOptionArray(),
</pre>
Ref. https://github.com/magento/magento2/commit/7b1ac83b92228803884f04cb74505b776bef59cd
  
## Magento 2.0.x Hidden PostCode Field in Cart Summary Block
* Detail: Hidden PostCode Field in Cart Summary Block
* Solve: <br /> app/code/Magento/Checkout/Block/Cart/LayoutProcessor.php
<br /> Line 99 
<pre>'visible' => true,
</pre>
to
<br /> Line 99 
<pre>'visible' => false,
</pre>
