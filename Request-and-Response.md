Classes [Milo\Github\Http\Request](https://github.com/milo/github-api/blob/master/src/Github/Http/Request.php) and [Milo\Github\Http\Response](https://github.com/milo/github-api/blob/master/src/Github/Http/Response.php) are envelopes for HTTP requests and response. They bring you a comfortable api to:

- add/set/get/check existency of HTTP headers
- get HTTP request method and URL
- get HTTP response code
- get HTTP request/response body
- make chain from responses

# Request
Class [Milo\Github\Http\Request](https://github.com/milo/github-api/blob/master/src/Github/Http/Request.php) is the HTTP request envelope. Example of usage:
```php
use Milo\Github\Http;

$method = Http\Request::POST;
$url = 'http://example.com/sniff';
$headers = [
    'Content-Type' => 'application/json',
];
$content = json_encode($_SERVER);

$request = new Http\Request($methods, $url, $headers, $content);

$request->getMethod();   # POST
$request->getUrl();      # http://example.com/sniff
$request->hasHeader('CONTENT-type');                      # TRUE
$request->getHeader('Accept-Encoding', 'default/value');  # default/value
$request->getHeadere();  # ['content-type' => 'application/json']
$request->getContent();  # ...

$request->addHeader('Content-Type', 'text/html');  # does nothing
$request->setHeader('Content-Type', 'text/html');  # changes the header
```

# Response
Usually you don't need to create them. It is a job of HTTP clients.

Response is similar to request, almost all header methods are common. Example:
```php
use Milo\Github\Http;

$code = 200;
$headers = [
    'ETag' => '"fooooooooooooooooooooha"',
];
$content = json_encode($_SERVER);

$response = new Http\Response($code, $headers, $content);

$response->getCode();      # 200
$response->getContent();   # ...

$response->getPrevious();  # see below
```

## Responses chain
HTTP clients perform a redirection on some HTTP response codes. You can get the previous response by `Response::getPrevious()`. It is similar to exceptions chaining.

Second case of chaining is a response caching. [CachedClient](https://github.com/milo/github-api/wiki/HTTP-clients#cachedclient) sets the `304 Not Modified` response as previous to response from cache.