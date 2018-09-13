There are cases where controllers won't be shown in their own window, but they are rendered inside other views.
Let's suppose we have the "orders" controller and the "orders_products" controller which have a foreign key to the order they belong to and another foreign key to the product they are refering to.
The classic N-M situation where an order can contain N products and each product can be present in M orders.
We will have a model that should look like this:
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
In the view there is not any "window" for these products in orders but only the edit form and the div used to view a single element.
Even the grid is not defined here but will be defined inside the controller that will shown these data (eg. orders).
The product_id will be managed by a Chooser in the edit form.

```html
<div id="view-{{ $controllerName }}"></div>
<div style="display: none" id="editForm-popup-template-{{ $controllerName }}" type="x-kendo/template">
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
                            @include('templates.widgets.chooser', [ 'field' => 'product_id' ])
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
<script id="script-{{ $controllerName }}">
    app().controllers['{{ $controllerName }}'].run = function () {
        this.name = '{{ $controllerName }}';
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

