# Add product attribute
go to backend add a new attribute and load into attribute set

# Add phtml 
create a file mrl_custom_features in
app/design/frontend/Mrl/mrlporto/Magento_Catalog/templates/product/view/

```
<?php

if (null !== $block->getProduct()->getCustomAttribute('mrl_custom_features')) {
    echo $block->getProduct()->getCustomAttribute('mrl_custom_features')->getValue();
}

?>
```

# Add block 

app/design/frontend/Mrl/mrlporto/Magento_Catalog/layout
```
<referenceBlock name="product.info.main">
<block class="Magento\Catalog\Block\Product\View" name="mrlcustom.features.show" before="-" as="mrl.custom.features" template="product/view/mrl_custom_features.phtml" >
</block>
</referenceBlock>
```
