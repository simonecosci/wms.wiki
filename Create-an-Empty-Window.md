# Empty Window
Creating a simple empty window is quite simple.
create a controller and a view (you don't need a model)

## The Controller
`app/Http/Controllers/MyEmptyController.php`
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Common\Controller;

class MyEmptyController extends Controller {

    protected $view = 'admin.my-empty-view';

}
```

## The View
`resources/views/admin/my-empty-view.blade.php`
```html
<div id="window-my-empty-view">
    <h1 style="text-align: center">My First Window</h1>
    <div style="style: padding: 10px">
        Hello World, I'm your fist window.<br>
        <button id="closeme" stype="button">Click me to close</button>
    </div>
</div>
<script id="script-my-empty-view">
    app().controllers['my-empty-view'].run = function () {
        this.name = "my-empty-view";
        this.stackOnOpen = false;
        this.window = $("#window-my-empty-view").kendoWindow({
            actions: ["minimize", "maximize", "Close"],
            height: "400px",
            width: "600px",
            title: "My Empty Window",
            visible: false,
            activate: function() {
                // ...
            },
            deactivate: function() {
                this.destroy();
                setTimeout(function () {
                    delete app().controllers['my-empty-view'];
                }, 50);
            }
        }).data("kendoWindow");
        this.window.center();
        var self = this;
        this.window.element.find("#closeme").on("click", function () {
            self.window.close();
        });     
    };
</script>
```
Add the voice in the menu controller or open a javascript console and type:
```javascript
controller("my-empty-view", function() { this.window.open(); });
```