There are cases where controllers won't be shown in their own window, but they are rendered inside other views.
Let's suppose we have the "orders" controller and the "orders-products" controller which have a foreign key to the order they belong to and another foreign key to the product they are refering to.
The classic N-M situation where an order can contain N products and each product can be present in M orders.
We will have an OrderProduct model class that should look like this:
`/App/Models/OrderProduct.php`
```php
<?php

namespace App\Models;

use App\Models\Common\CrudModel;

class OrderProduct extends CrudModel {

    protected $table = 'orders_products';
    protected $fillable = [
        'order_id',
        'product_id',
        'quantity',
        'price',
        'discount',
        'vat'
        // ...
    ];

    public static function query() {
        return parent::query()->with(['order', 'product']);
    }
    
    public function order() {
        return $this->belongsTo(Order::class);
    }
    
    public function product() {
        return $this->belongsTo(Product::class);
    }
    
}
```
The Controller is thin

`/App/Http/Controllers/Admin/OrdersProductsController.php`
```php
<?php

namespace App\Http\Controllers\Admin;

use Illuminate\Http\Request;
use App\Http\Controllers\Common\CrudController;
use App\Models\OrderProduct;

class OrdersProductsController extends CrudController {

    public function __construct(OrderProduct $model) {
        $this->model = $model;
    }
}
```

In the view, there's not a "window" for these _"products in orders"_.
There is only the edit form and the div used to view/edit a single element.
Even the grid is not defined here.
It will be defined inside the controller that will show it (eg. orders).
The product_id will be managed by a Chooser in the edit form.

`/app/resources/views/admin/orders-products.blade.php`
```html
<div id="view-orders-products"></div>
<div style="display: none" id="editForm-popup-template-orders-products" type="x-kendo/template">
    <div class="editForm-popup">
        <div class="divEdit">
            <table class="tableEdit">
                <tr>
                    <th>
                        <label for="product_id">Product</label><br>
                    </th>
                    <td>
                        <img id="product-image" style="float: left; width: 150px;">
                        <div style="float: left;">
                            @include('chooser', [ 'field' => 'product_id' ])
                        </div>
                    </td>
                </tr>
                <tr>
                    <th>
                        <label for="quantity">Quantity</label>
                    </th>
                    <td>
                        <input name="quantity" required="required" data-bind="value:quantity">
                    </td>
                </tr>
                <tr>
                    <th>
                        <label for="price">Price</label>
                    </th>
                    <td>
                        <input name="price" required="required" data-bind="value:price">
                    </td>
                </tr>
                <tr>
                    <th>
                        <label for="vat">Vat</label>
                    </th>
                    <td>
                        <input name="vat" required="required" data-bind="value:vat">
                    </td>
                </tr>
                <tr>
                    <th>
                        <label for="discount">Discount</label>
                    </th>
                    <td>
                        <input name="discount" required="required" data-bind="value:discount">
                    </td>
                </tr>
            </table>
        </div>
    </div>
</div>
<script id="script-orders-products">
    app().controllers['orders-products'].run = function () {
        this.name = 'orders-products';
        this.pageable = true;
        this.pageSize = 10;
        var $ctrl = this;
        var fields = {
            id: {
                type: "number",
                editable: false,
                nullable: true
            },
            product_id: {
                defaultValue: null,
                controllerName: this.name,
                type: "number",
                validation: {
                    required: false,
                    nullable: true
                },
                chooser: {
                    field: "product_id",
                    controller: "products",
                    path: "admin/products",
                    display: ['code'],
                    filter: {
                        "logic": "and",
                        "filters": [{
                                "operator": "eq",
                                "value": true,
                                "field": "visible"
                            }]
                    },
                    columns: [{
                            field: "id",
                            title: "ID",
                            width: 200,
                            hidden: true
                        }, {
                            field: "code",
                            title: "Code",
                            filterable: true
                        }, {
                            template: "#: data.brand ? data.brand.name : '' #",
                            field: "brand.name",
                            title: "Brand",
                            filterable: true
                        }, {
                            field: "visible",
                            title: "Visible",
                            filterable: true
                        }, {
                            template: function (dataItem) {
                                if (!dataItem.id) {
                                    return "";
                                }
                                return '<img src="/storage/products/' + dataItem.id + '.jpg" style="width: 50px;">';
                            },
                            resizable: true,
                            width: "50px",
                            title: "Image"
                        }]
                }
            },
            order_id: {
                type: "number",
                validation: {
                    required: true
                }
            },
            quantity: {
                defaultValue: 1,
                type: "number",
                validation: {
                    required: true,
                    min: 1
                }
            },
            price: {
                type: "number",
                validation: {
                    required: true
                }
            },
            discount: {
                type: "number",
                validation: {
                    required: true
                }
            },
            vat: {
                type: "number",
                validation: {
                    required: true
                }
            },
        };

        var columns = [{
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
                field: "quantity",
                title: "Quantity",
                format: "{0:n0}",
                attributes: {
                    style: "text-align: right"
                },
            }, {
                field: "price",
                title: "Price",
                format: "{0:c}",
                attributes: {
                    style: "text-align: right"
                }
            }, {
                field: "discount",
                title: "Discount",
                format: "{0:p2}",
                attributes: {
                    style: "text-align: right"
                },
                template: "#:kendo.format('{0:p2}', data.discount/100)#"
            }, {
                field: "vat",
                title: "Vat",
                format: "{0:p2}",
                attributes: {
                    style: "text-align: right"
                },
                template: "#:kendo.format('{0:p2}', data.vat/100)#"
            }, {
                field: "total",
                title: "Total Row",
                format: "{0:c2}",
                attributes: {
                    style: "text-align: right"
                },
            }
        };

        this.createUI({
            schema: {
                parse: function (response) {
                    var items = response.data || response;
                    for (var i = 0; i < items.length; i++) {
                        var total = items[i].quantity * items[i].price;
                        total = total - (total * (items[i].discount / 100));
                        total += total * items[i].vat / 100;
                        items[i].total = total;
                    }
                    response.data = items;
                    return response;
                }
            },
            pageSize: this.pageSize,
            windowDetails: {
                maxHeight: 700,
                width: 990
            },
            fields: fields,
            columns: columns,
            onView: function (container, model) {
                app().createWidgets($ctrl.name, container, model);
                container.find("[name=price]").kendoNumericTextBox({
                    enable: false,
                    format: "c",
                    min: 0,
                    decimals: 2
                });
                container.find("[name=discount],[name=vat]").kendoNumericTextBox({
                    enable: false,
                    format: "##.## '%'",
                    min: 0,
                    decimals: 2
                });
                container.find("[name=quantity]").kendoNumericTextBox({
                    enable: false,
                    format: "n0",
                    min: 1
                });
            },
            onEdit: function (container, model) {
                container.find("[name=price]").kendoNumericTextBox({
                    format: "c",
                    min: 0,
                    decimals: 2
                });
                container.find("[name=discount],[name=vat]").kendoNumericTextBox({
                    format: "##.## '%'",
                    min: 0,
                    decimals: 2
                });
                container.find("[name=quantity]").kendoNumericTextBox({
                    format: "n0",
                    min: 1
                });
            }
        });
    };
</script>
```
The Order interface will incapsulate the grid because it will be shown when an order is edited or viewed.
This is an example of an Orders grid
![](http://www.simonecosci.com/storage/app/media/SS-Orders.jpg)

And this is the order detail with a nested grid (orders-products)
![](http://www.simonecosci.com/storage/app/media/SS-OrderDetails.jpg)

## The Order Model
`/App/Models/Order.php`
```php
<?php

namespace App\Models;

use App\Models\Common\CrudModel;

class Order extends CrudModel {

    protected $table = 'orders';
    protected $fillable = [
        'customer_id',
        'date',
        'status',
        'total',
        'note',
    ];

    public static function query() {
        return parent::query()->with(['products']);
    }

    public function products() {
        return $this->hasMany(OrderProduct::class);
    }

    public function customer() {
        return $this->belongsTo(Customer::class);
    }

}
```

And in the view (on the edit/view actions) there will be an async call to orders-products controller to retrive the products ordered in the current order.
the asyncronous helper function 

`controller(name, callback)` 

accepts two parameter:
* the name of the controller
* the callback function

the WMS will check if the controller required is already loaded and if not will perform the ajax call to download the inteface elements.
```javascript
controller("orders-products", function() {
    // here you are in the controller namespace
    // use this to refer to nested elements
    this.dataSource; // handle the dataSource
    this.columns; // columns of the grid
    this.grid; // handle the kendoGrid
    this.window; // handle the window
    this.view(1); // view record with id=1
    this.edit(1); // edit record with id=1
    this.createUI(); // create the interface
    this.createGrid(); // create the grid
    // ...
});
```

inside the edit template of the order there should be a div with id "grid-orders-products".
This tells to WMS to use that div to build the orders-products grid.

`/app/resources/views/admin/orders.blade.php`
```html
<div id="window-orders">
    <div id="grid-orders"></div>
    <div id="view-orders"></div>
</div>

<div style="display: none" id="editForm-popup-template-{{ $controllerName }}" type="x-kendo/template">
    <div class="editForm-popup">
        <div id="tabstrip" class="tabstrip">
            <ul>
                <li class="k-state-active">General</li>
                <li>Products ordered</li>
            </ul>
            <div>
                <div class="divEdit">
                    <table class="tableEdit">
                        <tr>
                            <th>
                                <label for="customer_id">Customer</label>
                            </th>
                            <td>
                                @include('chooser', [ 'field' => 'customer_id' ])
                            </td>
                        </tr>
                        <tr>
                            <th>
                                <label for="date">Date</label>
                            </th>
                            <td>
                                <input name="date" required="required" data-bind="value:date">
                            </td>
                        </tr>
                        <tr>
                            <th>
                                <label for="note">Note</label>
                            </th>
                            <td>
                                <textarea class="k-textbox" style="height: 200px" name="note" data-bind="value:note"></textarea>
                            </td>
                        </tr>
                    </table>
                </div>
            </div>
            <div>
                <div id='grid-orders-products'></div>
            </div>
        </div>
    </div>
</div>
<script id="script-orders">
    app().controllers['orders'].run = function () {
        this.name = 'orders';
        this.pageable = true;
        var $ctrl = this;
        var fields = {
            id: {
                type: "number",
                editable: false,
                nullable: true
            },
            date: {
                type: "date",
                validation: {
                    required: true
                }
            },
            note: {
                validation: {
                    required: false
                }
            },
            customer_id: {
                defaultValue: null,
                type: "number",
                validation: {
                    required: false,
                    nullable: true
                },
                chooser: {
                    controllerName: this.name,
                    field: "customer_id",
                    controller: "customers",
                    path: "admin/customers",
                    display: ['first_name', 'last_name', 'email'],
                    columns: [{
                            title: 'Name',
                            field: 'first_name'
                        }, {
                            title: 'Surname',
                            field: 'last_name'
                        }, {
                            title: 'Email',
                            field: 'email'
                        }],
                    sort: [{
                            field: "first_name",
                            dir: "asc"
                        }, {
                            field: "last_name",
                            dir: "asc"
                        }]
                }
            }
        };


        var columns = [{ 
                field: "id",
                title: "ID",
                width: 150,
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
                width: 150,
                field: "customer.last_name",
                title: "Last name"
            }, {
                width: 150,
                field: "customer.first_name",
                title: "First name"
            }, {
                width: 200,
                field: "date",
                title: "date",
                format: "{0:dd-MM-yyyy HH:mm:ss}"
            }
        };

        this.createUI({
            dataSourceOptions: {
                sort: [{field: "date", dir: "desc"}],
            },
            commandPlace: "first", // place buttons view/edit/delete
            title: "Orders",
            fields: fields,
            columns: columns,
            window: {
                // main window size
                width: "70%"
            },
            windowDetails: {
                // view window size
                maxHeight: 700,
                width: 1000
            },
            grid: {
                excel: {
                    fileName: "Kendo UI Grid Export.xlsx",
                    proxyURL: "https://demos.telerik.com/kendo-ui/service/export",
                    filterable: true,
                    allPages: true
                },
                resizable: true,
                reorderable: true,
                toolbar: ["create", "excel"],
                editable: {
                    window: {
                        // edit window size
                        maxHeight: 700,
                        width: "70%"
                    }
                }
            },
            onView: function (container, model) {
                app().tabstrip(".tabstrip", container);
                app().createWidgets($ctrl.name, container, model);
                var text = container.find("[name=note]");
                text.kendoEditor(app().ui.editor.EMPTY);
                $(text.data("kendoEditor").body).attr("contenteditable", false);
                container.find("[name=date]").kendoDateTimePicker({
                    enable: false
                });
                // async call to get order's products
                controller("orders-products", function () {
                    var $ctrl = this;
                    var cols = this.columns.slice(0, -1); // remove the last col (actions) and use only the following  actions
                    cols.push({
                        command: [{
                                name: "view",
                                text: " ",
                                title: "Details",
                                width: "80px",
                                iconClass: "k-icon k-i-zoom",
                                click: function (e) {
                                    $ctrl.showDetails(e);
                                }
                            }]
                    });
                    this.dataSource.filter({field: "order_id", operator: 'eq', value: model.id});
                    this.grid = this.createGrid({
                        container: container,
                        toolbar: false,
                        columns: cols,
                        editable: false
                    });
                });
            },
            onEdit: function (container, model) {
                var title = !model.isNew() ? "<b>EDIT</b>" : "<b>NEW</b>";
                $(".k-window-title", container.parent()).html(title);
                app().tabstrip(".tabstrip", container);
                container.find("[name=note]").kendoEditor(app().ui.editor.FULL);
                container.find("[name=date]").kendoDateTimePicker();
                /**
                 * Here we call orders-products controller filtering results for order_id
                 * this.createGrid(); will create the orders-products grid in the specified container ...
                 * by default it uses the div with id "grid-orders-products"
                 * but you can specify another id in the configuration object
                 * id: "my-grid-of-product"
                 */
                controller("orders-products", function () {
                    this.dataSource.filter({field: "order_id", operator: 'eq', value: model.id});
                    this.grid = this.createGrid({
                        container: container,
                        toolbar: !model.isNew() && this.acl.create ? ["create"] : false,
                        columns: this.columns,
                        grid: {
                            edit: function (ev) {
                                ev.model.set("order_id", model.id);
                                ev.model.set("order", model);
                                var title = !ev.model.isNew() ? "EDIT" : "NEW";
                                $(".k-window-title", ev.container.parent()).html(title);
                                app().onEdit("orders-products", ev.container, ev.model);
                            },
                            editable: {
                                window: {
                                    maxHeight: 700,
                                    width: "80%"
                                }
                            }
                        }
                    });
                });              
            }
        });
    };
</script>

 ```