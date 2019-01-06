# Add product attribute
go to backend add a new attribute and load into attribute set

# Add phtml 
create a file presales_qty in
app/design/frontend/Mrl/mrlporto/Magento_Catalog/templates/product/view/

```
<?php 

if (null !== $block->getProduct()->getCustomAttribute('presales_qty')) {
    echo '<p><span style="font-size: x-large;"><span style="color: #ff0000;">已預售數量: </span>'
      .$block->getProduct()->getCustomAttribute('presales_qty')->getValue().'</span></p>';
}


?>
```

# Add block 

app/design/frontend/Mrl/mrlporto/Magento_Catalog/layout
```
<referenceBlock name="product.info.main">
<block class="Magento\Catalog\Block\Product\View" name="presales.qty.show" before="-" as="presales.qty" template="product/view/presales_qty.phtml" >
</block>
</referenceBlock>
```
