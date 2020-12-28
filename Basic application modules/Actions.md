Actions are methods from a controller that organizes the way every request is handled. An action is basically a function from a controller that does a specific job for a specific task.

_Example_: You have `ProductsController`, a controller that is responsible for organizing a product catalog from an ecommerce website. Within this controller you need to have specific actions for each functionality needed, like `listProductsAction()`, `addProductAction()`, `editProductAction()` and `deleteProductAction()`.

### Creating actions
In order to create an action inside a controller, you must create a new public function in the desired controller file stored into `app/controllers`. Function name must end with "Action".

_Example_
```php
<?php
    use Glowie\Controller;

    class NameController extends Controller{

       public function indexAction(){
           // action methods goes here
       }

       public function otherAction(){
           // other action methods goes here
       }

    }

?>
```

**Note:** action names SHOULD NOT include:
- accents
- dashes or underscores
- characters that are not letters or numbers

And for convention, every word in an action name must be capitalized, except for the first word.

### Default action
Every controller can have an optional `defaultAction()` method. If this method exists, it will be called before any other actions from the same controller are instantiated. 

This way you create common functions that will be propagated to the whole controller before anything happens.