# Add product attribute
go to backend add a new attribute and load into attribute set

# Add phtml 
create a file mrl_custom_stock in
/Magento_Catalog/templates/product/view/

```
<?php 

if (null !== $block->getProduct()->getCustomAttribute('mrl_custom_stock')) {
    echo '<p><span style="font-size: x-large;"><span style="color: black;">'.$block->getProduct()->getCustomAttribute('mrl_custom_stock')->getValue().' </span>'
      .$block->getProduct()->getExtensionAttributes()->getStockItem()->getQty().'</span></p>';
}

?>
```

# Add block 

app/design/frontend/Mrl/mrlporto/Magento_Catalog/layout
```
<referenceBlock name="product.info.main">
<block class="Magento\Catalog\Block\Product\View" name="mrlcustom.stockqty.show" before="-" as="mrlcustom.stockqty.qty" template="product/view/mrl_custom_stock.phtml" >
</block>
</referenceBlock>

```
