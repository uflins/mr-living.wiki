<!--- Alert Event
<script type="text/javascript">// <![CDATA[
require([
        'jquery',
        'Magento_Ui/js/modal/alert'
    ],
    function($, alert) {
    
      jQuery('#designer-home').on('click', 'a.alert-infoworking', function(event){
            alert({
               title: " 歡迎您",
               content: "為了提供您更好的體驗服務， 目前居哥團隊正在努力開發中。<br /> 目前可藉由<a href='https://www.facebook.com/mr.livingteam/'>MR. LIVING粉絲團</a>的標籤 「<a href='https://www.facebook.com/hashtag/%E5%B1%85%E5%AE%B6%E5%85%88%E7%94%9F%E9%80%9B%E8%A8%AD%E8%A8%88'>＃居家先生逛設計</a>」來瞭解我們的客戶分享。"
            })
       })
    }
);
// ]]></script>
--->
```
magento setup:static-content:deploy zh_Hant_TW
magento setup:static-content:deploy en_US
```
