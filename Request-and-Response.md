Classes [Milo\Github\Http\Request](https://github.com/milo/github-api/blob/master/src/Github/Http/Request.php) and [Milo\Github\Http\Response](https://github.com/milo/github-api/blob/master/src/Github/Http/Response.php) are envelopes for HTTP requests and response. They brings you a comfortable api to:

- add/set/get/check existency of HTTP headers
- get HTTP request method anf URL
- get HTTP response code
- get HTTP request/response body
- make chain from responses

# Responses chain
HTTP clients perform a redirection on some HTTP response codes. You can get the previous response by `Response::getPrevious()`. It is similar to exceptions chaining.

Second case of chaining is a response caching. [CachedClient](https://github.com/milo/github-api/wiki/HTTP-clients#cachedclient) sets the `304 Not Modified` response as previous to response from cache.