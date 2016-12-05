## jpegtran
```
find /var/www/html/magento2ce/pub/media/ -name "*.jpg" -type f -exec jpegtran -copy none -optimize -perfect -outfile {} {} \;
find /var/www/html/magento2ce/pub/media/ -name "*.JPG" -type f -exec jpegtran -copy none -optimize -perfect -outfile {} {} \;
find /var/www/html/magento2ce/pub/static/frontend/Mrl/mrlporto/zh_Hant_TW/images/ -name "*.jpg" -type f -exec jpegtran -copy none -optimize -perfect -outfile {} {} \;
```

## For pub/static
```
find /var/www/html/magento2ce/pub/static/frontend/Mrl/mrlporto/zh_Hant_TW/images/ -name "*.png" -type f -exec optipng -o 5 -strip all slider-bar.png rating-bar.png \;
find /var/www/html/magento2ce/pub/media/logo/default/ -name "*.png" -type f -exec optipng -o 5 -strip all logo_2.png \;

```
