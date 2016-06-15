## Core Config
<pre>
select * from core_config_data where path like '%base%url%';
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