## Core Config
<pre>
select * from core_config_data where path like '%base%url%';
</pre>
### Base URL
<pre>
UPDATE core_config_data 
	SET value = 'http://www.mrliving.com.tw/'
	WHERE 'web/unsecure/base_url' = path
;
</pre>
### Secure Base URL
<pre>
UPDATE core_config_data 
	SET value = 'https://www.mrliving.com.tw/'
	WHERE 'web/secure/base_url' = path
;
</pre>

### Base URL for Static View Files
<pre>
UPDATE core_config_data 
	SET value = null
	WHERE 'web/unsecure/base_static_url' = path
;
</pre>

### Secure Base URL for Static View Files
<pre>
UPDATE core_config_data 
	SET value = null
	WHERE 'web/secure/base_static_url' = path
;
</pre>

### Developer Config
<pre>
SELECT * FROM core_config_data WHERE path LIKE 'dev%';
</pre>