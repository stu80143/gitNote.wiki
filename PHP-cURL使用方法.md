### curl簡單說
1. curl 是一種php的lib
2. 可以透過url對伺服器進行操作
3. 支持多種協議和選項

### 查看curl是否開啟

可透過
```php
<?php
    phpinfo();
?>
```
如果可以看到
cURL support     : enabled
cURL Information : libcurl/7.21.0 OpenSSL/0.9.8o zlib/1.2.3

如果沒有看到類似內容
就需要去`php.ini`中更改相關內容
```
//取消註釋
extension=php_curl.dll
```

### curl基礎使用結構
```php
<?php
// 1. 初始化
$ch = curl_init();
// 2. 設置選項，包括URL
curl_setopt($ch, CURLOPT_URL, "http://www.url.com.tw");
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_HEADER, 0);
// 3. 執行並獲取HTML文檔內容
$output = curl_exec($ch);
// 4. 釋放curl句柄
curl_close($ch);
?>
```
