You can handle parameters from any kind of request directly from your controller, with zero complications, using:

`$this->get` - GET parameters.\
`$this->post` - POST parameters.\
`$this->request` - REQUEST parameters (both GET and POST).

Every variable returns an associative array with all fields keys and values.

_Example_\
**form view**
```html
<form method="post" action="form/send">
    <input type="text" name="user" value="glowie">
    <input type="password" name="password" value="123">
</form>
```

**FormController.php**
```php
public function sendAction(){
    $data = $this->post; # returns:
    # [
    #   'user' => 'glowie',
    #   'password' => '123'
    # ]
}
```