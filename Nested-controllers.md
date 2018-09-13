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
                                return '<img src="/storage/products/' + dataItem.id + '_2.jpg" style="width: 50px;">';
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

```