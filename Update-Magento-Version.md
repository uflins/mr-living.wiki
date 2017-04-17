#Backup env files & DBs
先把整份 html\magento2ce\ 備份以及DB備份


# Update Magento Version
* update processing
<pre>mkdir magento2-2.0.x && cd magento2-2.0.x && wget https://dl.dropboxusercontent.com/u/49719918/magento2-2.0.x.zip</pre>
<pre>unzip magento2-2.0.x</pre>
<pre>cd magento2-2.0.x</pre>
<pre>magento maintenance:enable</pre>
<pre>cp -R * /var/www/html/magento2ce/</pre>
<pre>cd /var/www/html/magento2ce/</pre>
<pre>composer update</pre>
<pre>magento setup:upgrade</pre>
<pre>rm -rf var/di</pre>
<pre>magento setup:di:compile</pre>
<pre>magento maintenance:disable</pre>
* check and renew customization files.

```
magento setup:static-content:deploy zh_Hant_TW
magento setup:static-content:deploy en_US
```