A controller is the heart of your application. It is responsible for handling user requests and control the flow of your app, making the interconnection between all its modules. This means loading graphic interfaces, doing database requests, doing logics and every other backend functionalities.

### Creating controllers
Creating a controller for your application is extremely easy. A controller is a simple PHP file with a controller class stored in `app/controllers` folder.

This is the default snippet for a controller file:

```php
<?php
    use Glowie\Controller;

    class NameController extends Controller{

       // Controller actions here

    }

?>
```

You must set the name of your controller followed by "Controller" at the end. In the snippet above, simply replace "Name" for your controller name.

**Note:** controller names SHOULD NOT include:
- accents
- dashes or underscores
- characters that are not letters or numbers

And for convention, every word in a controller name must be capitalized.

_Example:_ for creating a `Hello world` controller, the name must be `HelloWorldController`.

Next step is create some actions for your controller, see [[Actions|Actions]] for more info.