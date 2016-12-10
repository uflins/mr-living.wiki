## List
* Ubuntu 16.04 lTS
* openssl 1.0.2g
```
apt-cache policy openssl
```
* nginx 1.10.0 確定built on openssl 1.0.2g
```
nginx -V
```
* php 7.0.8 確定built on openssl 1.0.2g
```
php -i | grep "SSL Version"
```
* Redis 3.2
* smtp Mail server
* Magento2.0.9
* LetsEncrypts
* MySQL Client 5.7
* Composer 1.2.2

## Checking
### Nginx check
* 檢查設定
```
sudo nginx -t
```
* 重新啟動
```
sudo systemctl restart nginx
```
* 檢查支持 OCSP Stapling 
```
openssl s_client -connect myexample.org:443 -tls1 -tlsextdebug -status
```
正確回應 OCSP Response Data:OCSP Response Status: successful (0x0)

## Reference 
* [安裝php7](https://www.howtoforge.com/tutorial/installing-nginx-with-php7-fpm-and-mysql-on-ubuntu-16.04-lts-lemp/)
* [Let's Encrypt on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04)
* [TLS 握手优化详解](https://imququ.com/post/optimize-tls-handshake.html#toc-4)
* [Let' encrypt - nginx - OCSP stapling](http://unix.stackexchange.com/questions/259430/let-encrypt-nginx-ocsp-stapling)
* [設定-gmail-smtp-寄送-email](http://www.iknorns.com/%e8%a8%ad%e5%ae%9a-gmail-smtp-%e5%af%84%e9%80%81-email-magento2/)
* [Nginx：使用 HttpGzipModule](http://nginx.org/en/docs/http/ngx_http_gzip_module.html)

## Testing Performance Site
* https://tools.keycdn.com/http2-test
* https://www.webpagetest.org/
* https://developers.google.com/speed/pagespeed/insights/
* https://www.ssllabs.com/ssltest/index.html