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


