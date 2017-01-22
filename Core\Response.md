Responsible for returning user input ($_GET and $_POST).

## Getting user input

Use the method `Response::get('variable_name');` to get GET and POST data.

Say that you have the form below:

```html
<form method="POST" action="myform">
   <label>My Name Is:</label>
   <input type="textbox" name="myname"><br>
   <label>My Age Is:</label>
   <input type="textbox" name="myage">
   <input type="submit" value="Submit">
</form>
```

And say you have your route (in routes/web.php) set to this:

`Router::post('myform', 'Controller\Form@getDetails');`

On your controller, you can do this:

```php
namespace Controller;

use Core\Response;

class Form {
  public function getDetails()
  {
       echo Response::get('myname');
       echo Response::get('myage');
  }
}
```

## Redirecting to a page

Use the method `Response::redirect('any/location');` to redirect to a page.