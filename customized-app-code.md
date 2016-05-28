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