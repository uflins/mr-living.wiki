# Architecture

# Configure
* HTTPS (SSL) enable
* CORS solve http://enable-cors.org/server_apache.html
<pre>
#啟動 apache2 header 模組
$sudo a2enmod headers
$sudo service apache2 restart
</pre><pre>
#修改 static folder 的 .htaccess
mgtmrl@.../pub/static$ vim .htaccess
#加入以下於 **VirtualHost** Block
Header set Access-Control-Allow-Origin "https://www.mrliving.com.tw"
Header set Access-Control-Allow-Methods "POST, GET, OPTIONS"
Header set Access-Control-Max-Age "2592000"
</pre><pre>
#測試 -t
$sudo apachectl -t
</pre><pre>
#重新讀入設定檔
$sudo service apache2 reload
</pre>

啟動 apache2 header 模組
a2enmod headers



* CDN setting

## Validate
<pre>
$ curl -I -s -X GET -H \
"Origin: www.mrliving.com.tw" \
https://static.mrliving.com.tw/_cache/merged/af4abeaf6268f3270bb58b95743785ef.min.js
</pre>
確認回應內容有以下字串
`Access-Control-Allow-Origin: https://www.mrliving.com.tw`
## Ref:
* https://buzzorange.com/techorange/2016/07/20/http2/
* http://www.developers-paradise.com/wp-content/uploads/2016/05/20-Branko-Toic-Http2-in-Magento-2.pdf
* https://tools.keycdn.com/http2-test
* https://blog.gtwang.org/linux/ubuntu-linux-install-latest-nginx-with-http2-support/
* https://blog.othree.net/log/2015/10/19/apache2-http2/
* https://httpd.apache.org/docs/2.4/mod/mod_http2.html