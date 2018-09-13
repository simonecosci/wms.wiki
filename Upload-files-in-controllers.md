# File Uploads
Controllers that have file uploads (eg Products) can use the **UploadTrait**

```php
<?php

namespace App\Http\Controllers\Admin;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\File;
use App\Http\Controllers\Common\CrudController;
use App\Models\Product;
use App\Traits\UploadTrait;
use Intervention\Image\Facades\Image;

class ProductsController extends CrudController {

    use UploadTrait;

    protected $reopenOnSave = true; // this will cause the reopening of the edit window after insert
    
    public function __construct(Product $model) {
        $this->model = $model;
    }

    // ...
}
```
The model only have to indicate the folder where the file have to be placed.
```php
<?php

namespace App\Models;

use Illuminate\Support\Facades\File;
use App\Models\Common\CrudModel;

class Product extends CrudModel {

    use CombineTrait;
    
    protected $table = 'products';
    protected $uploadFolder = 'products'; // will be placed in /storage/app/public/products/

    // ...

}

```
In the view we have to create the upload widget.
```html
...
<div>
    <div class="divEdit">
        <table class="tableEdit">
            <tr id="file-selection">
                <th>
                    <label for="file">Upload</label>
                </th>
                <td>
                    <input type="file" name="file">
                </td>
            </tr>
            <tr id="file-preview">
                <th>
                    <label for="image">Image</label>
                </th>
                <td>
                    <img />
                </td>
            </tr>
        </table>
    </div>
</div>
...

```

And in the script simply add this code in the **onView** function
```javascript
                $("#file-selection", container).remove();
                $("#file-preview img", container).attr("src", "/storage/products/" + model.id + ".jpg?_=" + $.now());
                $("#file-preview img", container).css({
                    cursor: "pointer",
                    with: "150px"
                }).on("click", function () {
                    var src = $(this).attr("src");
                    if (!src)
                        return;
                    var img = $("<img/>").attr("src", src);
                    $("<div/>").html(img).kendoWindow({
                        actions: ["Close"],
                        title: src,
                        height: "80%",
                        close: function () {
                            this.destroy();
                        }
                    }).data("kendoWindow").center().open();
                });

```

And this code in the **onEdit** function
```javascript

                if (model.isNew()) {
                    // disable all tabstrips except first (general)
                    var ts = $("#tabstrip", container).data("kendoTabStrip");
                    ts.enable(ts.tabGroup.children(":not(:first)"), false);
                    $("#file-selection", container).remove();
                    $("#file-preview", container).remove();
                } else {
                    var src = "/storage/products/" + model.id + ".jpg";
                    try {
                        var image = new Image();
                        image.onload = function () {
                            $("#file-preview img", container).attr("src", src + "?_=" + $.now());
                        };
                        image.src = src + "?_=" + $.now();
                    } catch (e) {
                    }

                    $("#file-selection [name=file]", container).kendoUpload({
                        async: {
                            saveUrl: app().service.url + "/admin/products/upload?id=" + model.id,
                            removeUrl: app().service.url + "/admin/products/remove?id=" + model.id,
                            autoUpload: true
                        },
                        success: function (e) {
                            if (e.operation === "upload")
                                $("#file-preview img", container).attr("src", src + "?_=" + $.now());
                            else
                                $("#file-preview img", container).removeAttr("src");
                        }
                    });
                    $("#file-preview img", container).css({
                        cursor: "pointer",
                        width: "150px"
                    }).on("click", function () {
                        var src = $(this).attr("src");
                        if (!src)
                            return;
                        var img = $("<img/>").attr("src", src);
                        $("<div/>").html(img).kendoWindow({
                            actions: ["Close"],
                            title: src,
                            height: "80%",
                            close: function () {
                                this.destroy();
                            }
                        }).data("kendoWindow").center().open();
                    });

                }

```