Responsible for returning user input ($_GET and $_POST).

## Getting user input

Use the method `Response::get('variable_name');` to get GET and POST data.

Say that you have the form below:

<pre>
&lt;form method="POST" action="myform">
   &lt;label>My Name Is:&lt;/label>
   &lt;input type="textbox" name="myname">&lt;br>
   &lt;label>My Age Is:</label>
   &lt;input type="textbox" name="myage">
   &lt;input type="submit" value="Submit">
&lt;/form>
</pre>

And say you have your route (in routes/web.php) set to this:

`Router::post('myform', 'Controller\Form@getDetails');`

On your controller, you can do this:

<pre>
namespace Controller;
use Core\Response;
class Form {
  public function getDetails()
   {
       <b>echo Response::get('myname');
       echo Response::get('myage');</b>
   }
}
</pre>

## Redirecting to a page

Use the method `Response::redirect('any/location');` to redirect to a page.