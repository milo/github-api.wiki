Sending an OAuth token withing a request is one of the authentication ways. If you need a small amount of tokens, you can create them manually at [Applications setting](https://github.com/settings/applications) page. Click to `Generate new token`, copy the token string and:
```php
$token = new Milo\Github\OAuth\Token('.s.e.c.r.e.t.');
```

Following chapter describes a token obtaining by [web flow](https://developer.github.com/v3/oauth/#web-application-flow).

## Obtain token by web flow
Class [Milo\Github\OAuth\Login](https://github.com/milo/github-api/blob/master/src/Github/OAuth/Login.php) helps you. Workflow to obtain the token in a short:

1. you redirect user to Github web page
2. user allows access for your application
3. after agree-click, user is redirected back to your application with code in URL
4. you get the code and send POST request to obtain the token
5. you have the token

Let's obtain the token. At first, register your application at Github web site:
```
Account Settings
    -> Applications
        -> Developer applications
            (Register new application)
```
There you get a `$clientId` and `$clientSecret` which you will need. Read about [token scopes](https://developer.github.com/v3/oauth/#scopes) and let's code:

```php
use Milo\Github;

session_start();

$config = new Github\OAuth\Configuration($clientId, $clientSecret, ['user', 'repo']);
$storage = new Github\Storages\SessionStorage;  # default naive implementation
$login = new Github\OAuth\Login($config, $storage);

# Your application URL
$appUrl = 'https://my.application.tld/index.php';

# Token obtaining
if ($login->hasToken()) {
    $token = $login->getToken();

} else {
    if (isset($_GET['back'])) {
        $token = $login->obtainToken($_GET['code'], $_GET['state']);
        header("Location: $appUrl");  # drop the 'code' and 'state' from URL
        die();

    } else {
        # Performs redirect to Github page
        $login->askPermissions("$appUrl?back=1");
    }
}
```

Example should be pretty straightforward but few notes:

- `Login::askPermissions()` performs the HTTP redirection and dies. If you wish, pass a callback as 2nd arguments and make redirection by your own. And don't forget to die().

- Login class needs session to store a security information and the token. There is used the [Milo\Github\Storages\SessionStorage](https://github.com/milo/github-api/blob/master/src/Github/Storages/SessionStorage.php) class which is a very naive implementation. Implement your own storage by [ISessionStorage](https://github.com/milo/github-api/blob/master/src/Github/Storages/ISessionStorage.php) if you wish.

- The token is stored in session storage. Drop it by `Login::dropToken()` if you wish.

## Token usage
Once you have a token, pass it to API. It will be used every Github API request.
```php
$api = new Milo\Github\Api;
$api->setToken($token);
```