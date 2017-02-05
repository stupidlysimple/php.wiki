Responsible for returning response from the server to the user.

## Redirecting to a page

Use the method `Response::redirect('any/location');` to redirect to a page.

## Redirecting to a page with a flash messages

```php
Response::redirect('login')->with(['message'=>'Hello']);
```