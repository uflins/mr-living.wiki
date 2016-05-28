# lib/web
## Remove the hidden action of html dom **pageWrapper** on touchScreen device
* Detail: magento v2.0.6; porto theme; 
* Issue: First clicking the product image to show fullscreen by fotorama-plugin, the html dom **pageWrapper** will be added a **hidden attribute**. And then close the fullscreen, the page will be empty because the **hidden attribute** does not be remove from the html dom **pageWrapper**.

* Solve: _lib/web/mage/gallery/gallery.js_ remove the hidden function. <br />
`// self.settings.$pageWrapper.hide();` 

## Remove the button of (+)(-) in fotorama-plugin fullscreen 

# lib/internal