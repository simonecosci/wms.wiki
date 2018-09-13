# Empty Window
Creating a simple empty window is quite simple.
create a controller and a view (you don't need a model)

## The Controller
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Common\Controller;

class MyEmptyController extends Controller {

    protected $view = 'admin.my-empty';

}
```

## The View
```html
<div id="window-my-empty">    
</div>
<script id="script-my-empty">
    app().controllers['my-empty'].run = function () {
        this.name = "about";
        this.stackOnOpen = false;
        this.window = $("#window-my-empty").kendoWindow({
            actions: ["Close"],
            height: "400px",
            width: "600px",
            title: "My Empty Window",
            visible: false,
            modal: true,
            activate: function() {
                // ...
            },
            deactivate: function() {
                this.destroy();
                setTimeout(function () {
                    delete app().controllers['my-empty'];
                }, 50);
            }
        }).data("kendoWindow");
        this.window.center();
    };
</script>
```