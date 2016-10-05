#Backup env files & DBs
app/etc/...


# Update Magento Version
* update processing
<pre>mkdir magento2-2.0.x && cd magento2-2.0.x && wget https://dl.dropboxusercontent.com/u/49719918/magento2-2.0.x.zip</pre>
<pre>unzip magento2-2.0.x</pre>
<pre>cd magento2-2.0.x</pre>
<pre>cp -R * /var/www/html/magento2ce/</pre>
<pre>composer update</pre>
<pre>rm -rf var/rcache/* var/di/* var/generation/* var/view_preprocessed/*</pre>
<pre>magento setup:upgrade</pre>
* check and renew customization files.