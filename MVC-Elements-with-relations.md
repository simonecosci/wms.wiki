# Create an MVC Element with a relation

Let's suppose we have to create the "Customer" Element and that its structure is something like this:
* id
* first_name
* last_name
* email
* country_id

Where country_id is a foreign key to "countries" database table.
When we create/edit a customer there will be a dropdown containing all the countries where the user have to choose from to assign a specific country to the current customer.

To create the country element you have to first read [here](https://github.com/simonecosci/wms/wiki/How-to-add-an-MVC-Element)

First create the migration:

`php artisan make:migration create_customers_table --create=customers`

edit the file `database/migrations/<date>_create_customers_table.php`


```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateCustomersTable extends Migration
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
            $table->string('first_name', 128);
            $table->string('last_name', 128);
            $table->string('email', 128);
            $table->unsignedInteger('country_id')->nullable();
            $table->timestamps();
        });
        Schema::disableForeignKeyConstraints();
        Schema::table('customers', function (Blueprint $table) {
            $table->foreign('country_id')
                    ->references('id')
                    ->on('countries')
                    ->onDelete('cascade')
            ;
        });
        Schema::enableForeignKeyConstraints();
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('customers');
    }
}
```

Then run it

`php artisan migrate`


And finally create the 3 MVC files
## The Model
```php
<?php

namespace App\Models;

use App\Models\Common\CrudModel;

class Customer extends CrudModel {

    protected $table = 'customers';
    protected $fillable = [
        'first_name',
        'last_name',
        'email',
        'country_id'
    ];

    public static function query() {
        return parent::query()->with(['country']);
    }

    public function country() {
        return $this->belongsTo(Country::class);
    }

}
```
## The Controller
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Common\CrudController;
use App\Models\Customer;

class CustomersController extends CrudController {

    public function __construct(Customer $model) {
        $this->model = $model;
    }
}
```
## The View
```html
<div id="window-{{ $controllerName }}">
    <div id="grid-{{ $controllerName }}"></div>
    <div id="view-{{ $controllerName }}"></div>
</div>
<div style="display: none" id="editForm-popup-template-{{ $controllerName }}">
    <div class="editForm-popup">
        <div class="divEdit">
            <table class="tableEdit">
                <tr>
                    <th>
                        <label for="first_name">First Name</label>
                    </th>
                    <td>
                        <input type="text" class="k-textbox" name="first_name" required="required" data-bind="value:first_name">
                    </td>
                </tr>
                <tr>
                    <th>
                        <label for="last_name">Last Name</label>
                    </th>
                    <td>
                        <input type="text" class="k-textbox" name="last_name" required="required" data-bind="value:last_name">
                    </td>
                </tr>
                <tr>
                    <th>
                        <label for="email">Email</label>
                    </th>
                    <td>
                        <input type="text" class="k-textbox" name="email" required="required" data-bind="value:email">
                    </td>
                </tr>
                <tr>
                    <th>
                        <label for="country_id">Country</label>
                    </th>
                    <td>
                        <select name="country_id" data-bind="value:country_id"></select>
                    </td>
                </tr>
            </table>
        </div>
    </div>
</div>
<script id="script-{{ $controllerName }}">
    app().controllers['{{ $controllerName }}'].run = function () {
        this.name = '{{ $controllerName }}';
        this.pageable = true;
        var $ctrl = this;
        var fields = {
            id: {
                type: "number",
                editable: false,
                nullable: true
            },
            first_name: {
                type: "string",
                validation: {
                    required: true
                }
            },
            last_name: {
                type: "string",
                validation: {
                    required: true
                }
            },
            country_id: {
                defaultValue: null,
                type: "number",
                validation: {
                    required: true,
                },
                select: {
                    controller: "countries",
                    path: "admin/countries",
                    textField: "name",
                    valueField: "id"
                }
            }
        };

        var columns = [{
                field: "id",
                title: "ID",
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
                        template: function(args) {
                            args.element.kendoNumericTextBox({
                                format: "n0",
                                decimals: 0,
                                step: 1
                            });
                        }
                    }
               }
            }, {
                field: "first_name",
                title: "Name"
            }, {
                field: "last_name",
                title: "Surname"
            }, {
                field: "email",
                title: "Email"
            }, {
                field: "country.name",
                template: "#: data.country ? data.country.name : '' #",
                title: "Country"
            }];

        this.createUI({
            title: "Customers",
            fields: fields,
            columns: columns,
            windowDetails: {
                width: "70%",
                height: "80%"
            },
            grid: {
                editable: {
                    window: {
                        width: "70%",
                        height: "80%"
                    }
                }
            },
            onView: function (container, model) {
                app().createWidgets($ctrl.name, container, model);

            },
            onEdit: function (container, model) {
            }
        });
    };
</script>

```

In fields we have declared for country_id that will be rendered as an html select and that data will be taken from countries controller
```
                select: {
                    controller: "countries",
                    path: "admin/countries",
                    textField: "name",
                    valueField: "id"
                }
```
![](http://www.simonecosci.com/storage/app/media/SS-NewCustomer.jpg)
