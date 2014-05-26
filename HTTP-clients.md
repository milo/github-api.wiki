This library brings you two (three) HTTP client implementations. [Milo\Github\Http\CurlClient](https://github.com/milo/github-api/blob/master/src/Github/Http/CurlClient.php) and [Milo\Github\Http\StreamClient](https://github.com/milo/github-api/blob/master/src/Github/Http/StreamClient.php). cURL client is used as default when cURL extension is loaded. If not, StreamClient is used.

## CurlClient
Client uses cURL extension. You can pass [cURL options](http://php.net/manual/en/function.curl-setopt.php) to its constructor. Some of them are hard-coded in class implementation, check out the source code.
```php
# Without parameters
$client = new Milo\Github\Http\CurlClient;

# Set some SSL parameters
$client = new Milo\Github\Http\CurlClient([
    CURLOPT_SSL_VERIFYPEER => TRUE,
    CURLOPT_CONNECTTIMEOUT => 2,
]);
```

## StreamClient
This client uses `file_get_contents()` and HTTP context. You can pass [SSL context](http://php.net/manual/en/context.ssl.php) options by constructor.
```php
# Without parameters
$client = new Milo\Github\Http\StreamClient;

# Set some SSL parameters
$client = new Milo\Github\Http\CurlClient([
    'verify_peer' => TRUE,
    'cafile' => '/etc/ssl/trusted.ca.pem',
]);
```

## CachedClient
It is not real client. It is a client wrapper with caching capability. The reason for the client is the [rate limiting](https://developer.github.com/v3/#rate-limiting).

It uses [Milo\Github\Storages\ICache](https://github.com/milo/github-api/blob/master/src/Github/Storages/ICache.php) interface to store cacheable responses. Default naive implementation is the [FileCache](https://github.com/milo/github-api/blob/master/src/Github/Storages/FileCache.php).
```php
$cache = new Milo\Github\Storages\FileCache('/tmp');
$client = new Milo\Github\Http\CachedClient($cache);

# Or specify inner client explicitly
$cache = new Milo\Github\Storages\FileCache('/tmp');
$innerClient = new Milo\Github\Http\StreamClient;
$client = new Milo\Github\Http\CachedClient($cache, $innerClient);

# Get the inner client
$client->getInnerClient();
```

# SSL certificates
Both clients (`CurlClient` and `StreamClient`) do not check a peer CA certificate validity by default. To enable it, pass proper parameters by their constructors.

(Maybe they should check it by default, but I smell problems. @milo)

# Debugging
Client interface has `onRequest()` and `onResponse()` methods just for debugging purpose.
```php
$client->onRequest(function(Milo\Github\Http\Request $request) {
    var_dump($request);
});

$client->onResponse(function(Milo\Github\Http\Response $response) {
    var_dump($response);
});
```