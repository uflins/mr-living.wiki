# Architecture

# Configure
* HTTPS (SSL) enable
<pre>
#檢查 openssl 版本
$apt-cache policy openssl
</pre>
#檢查php built on openssl version
<pre>
php -i | grep "SSL Version"
</pre>
#檢查Nginx built on openssl version
<pre>
nginx -V
</pre>
# 檢查apache2版本 /usr/lib/apache2/modules 中是否有 mod_http2.so
# 與 /etc/apache2/mods-available/http2.load
# 啟動 http2 模組
<pre>
$ a2enmod http2
</pre>
* CORS solve http://enable-cors.org/server_apache.html
<pre>
#啟動 apache2 header 模組
$sudo a2enmod headers
$sudo service apache2 restart
</pre><pre>
#修改 static folder 的 .htaccess
$ vim .htaccess
#加入以下Block
`<IfModule mod_headers.c>
    <FilesMatch .*\.(eot|ttf|otf|woff|woff2)$>
        Header set Access-Control-Allow-Origin "*"
        Header set Age "484068"
    </FilesMatch>
    <FilesMatch .*\.(html|json)$>
        SetEnvIf Origin "http(s)?://(www\.)?(mrliving.com.tw|mrliving.co|mrliving.tw)$" AccessControlAllowOrigin=$0
        Header add Access-Control-Allow-Origin %{AccessControlAllowOrigin}e env=AccessControlAllowOrigin
        Header set Age "600"
    </FilesMatch>
</IfModule>`
</pre><pre>
#測試 -t
#Apache
$sudo apachectl -t
#Nginx
$sudo nginx -c /etc/nginx/nginx.conf -t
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
* https://istlsfastyet.com/
* https://buzzorange.com/techorange/2016/07/20/http2/
* http://www.developers-paradise.com/wp-content/uploads/2016/05/20-Branko-Toic-Http2-in-Magento-2.pdf
* https://tools.keycdn.com/http2-test
* https://blog.gtwang.org/linux/ubuntu-linux-install-latest-nginx-with-http2-support/
* https://blog.othree.net/log/2015/10/19/apache2-http2/
* https://httpd.apache.org/docs/2.4/mod/mod_http2.html