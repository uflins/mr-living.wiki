The fix is actually pretty easy.

Change line 40 of page-cache.js
```
.prop('href', element.prop('src'))
```
To:
```
.prop('href', $(element).prop('src'))
```