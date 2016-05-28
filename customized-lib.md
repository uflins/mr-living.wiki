# lib/web
## Remove the hidden action of html dom **pageWrapper** on touchScreen device
* Detail: magento v2.0.6; porto theme; 
* Issue: First clicking the product image to show fullscreen by fotorama-plugin, the html dom **pageWrapper** will be added a **hidden attribute**. And then close the fullscreen, the page will be empty because the **hidden attribute** does not be remove from the html dom **pageWrapper**.

* Solve: _lib/web/mage/gallery/gallery.js_ remove the hidden function. <br />
`// self.settings.$pageWrapper.hide();` 

## Remove the button of (+)(-) in fotorama-plugin fullscreen 
* Detail: magento v2.0.6; porto theme; 
* Issue: These button is not required.
* Solve: <br/>
   _lib/web/magnifier/magnifier.js_  
   remove `fotorama__zoom-in` and `fotorama__zoom-out` event. <br/><br/>
   _lib/web/mage/gallery/gallery.html_  
   add `style="display: none;"`

# lib/internal
## Modified price decimal format on front-end
* Detail: magento v2.0.6; porto theme;
* Issue: The price format still has no perfect config for different currency. The hard code modified is necessary.
* Solve: <br/>
   _lib/internal/Magento/Framework/Pricing/PriceCurrencyInterface.php_
<pre>const DEFAULT_PRECISION = 2;</pre> to <pre>const DEFAULT_PRECISION = 0;</pre>
   _lib/internal/Magento/Framework/Locale/Format.php_
<pre>'requiredPrecision' => $requiredPrecision,</pre> to <pre>'requiredPrecision' => 0,</pre>

##