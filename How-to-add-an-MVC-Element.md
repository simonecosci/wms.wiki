# Add an MVC Element
To create MVC Elements you have to create 3 files:
* a model
* a view
* a controller

Let's create a simple "Country" entity.
Refer to Laravel documentation to scaffold the migration file
https://laravel.com/docs/5.5/migrations#generating-migrations

`php artisan make:migration create_countries_table --create=countries`

edit the file `database/migrations/<date>_create_countries_table.php`

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateCountriesTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('customers', function (Blueprint $table) {
            $table->engine = 'InnoDB';
            $table->increments('id');
            $table->string('name', 128);
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('countries');
    }
}
```

then run the migration

`php artisan migrate`

Now create the model `app/Models/Country.php`

```php
<?php

namespace App\Models;

use App\Models\Common\CrudModel;

class Country extends CrudModel {

    protected $table = 'countries';
    protected $fillable = ['name'];
    
}
```

Then create the controller `app/Http/Controllers/Admin/CountriesController.php`

```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Common\CrudController;
use App\Models\Country;

class CountriesController extends CrudController {

    public function __construct(Country $model) {
        $this->model = $model;
    }

}
```
and finally create the view `resources/views/admin/countries.blade.php`
```html
<div id="window-{{ $controllerName }}">
    <div id="grid-{{ $controllerName }}"></div>
    <div id="view-{{ $controllerName }}"></div>
</div>
<div style="display: none" id="editForm-popup-template-{{ $controllerName }}" type="x-kendo/template">
    <div class="divEdit">
        <table class="tableEdit">
            <tr>
                <th>
                    <label for="name">Name</label>
                </th>
                <td>
                    <input type="text" class="k-textbox" name="name" required="required" data-bind="value:name">
                </td>
            </tr>
        </table>
    </div>
</div>
<script id="script-{{ $controllerName }}">
    app().controllers['{{ $controllerName }}'].run = function () {
        this.name = '{{ $controllerName }}';
        this.pageable = false;
        var $ctrl = this;
        this.createUI({
            title: "Countries",
            fields: {
                id: {
                    type: "number",
                    editable: false,
                    nullable: true
                },
                name: {
                    type: "string",
                    validation: {
                        required: true
                    }
                }
            },
            columns: [{
                field: "id",
                title: "ID",
                width: 200,
                hidden: true,
                filterable: {
                    ui: function (element) {
                        element.kendoNumericTextBox({
                            format: "n0",
                            decimals: 0,
                            step: 1
                        });
                    },
                    cell: {
                        template: function (args) {
                            args.element.kendoNumericTextBox({
                                format: "n0",
                                decimals: 0,
                                step: 1
                            });
                        }
                    }
                }
            }, {
                    field: "name",
                    title: "Name"
                }],
            onView: function (container, model) {
                app().createWidgets($ctrl.name, container, model);
            },
            onEdit: function (container, model) {

            }
        });

    };
</script>
```
At this point you can add the menu voice by using the `Application -> Menus` interface
Click "Add new record" and fill the form

![](http://www.simonecosci.com/storage/app/media/SS-Create-Voice-Menu.jpg)

Drag'n'drop the menu voice in the tree and click "Save changes".
Finally click "Publish" and refresh the browser.
As icons can be found and used these
https://docs.telerik.com/kendo-ui/styles-and-layout/icons-web
(name without k-i-)

