# Nested grids
Now we can create the **orders-products** controller which will store the quantity of the ordered products.
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder10.jpg)
## The DataModel
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder11.jpg)
## The Relations
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder12.jpg)
## The Grid
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder13.jpg)
And after that you can add a "nested" grid to your Orders

Reopen the **order** record in **MvcElements** and add a nested grid to point to **orders-products** on the field **order_id**
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder14.jpg)

Go to Operations and create all files for all controllers made.
Add them all to the menu except orders-products (which will be nested inside orders), publish the menu and test what you've done.

# Run this example

If you want to run this complete example open the file `database/seeds/DatabaseSeeder.php` and uncomment (enable) the last call to **MvcElementsTableSeeder** class

```php
$this->call(UsersTableSeeder::class);
$this->call(MenusTableSeeder::class);
$this->call(MvcElementsTableSeeder::class);
```
dump the autoload

`composer dump-autoload`

then refresh the migrations

`php artisan migrate:fresh --seed`

now you'll have 5 records in the MvcElements interface .

for each one of them, create and run the migration and scaffold the code. Use the voices in the Mvc Example menu to verify that all it's working.

The migrations should be executed following a logic order. Tables without foreign keys first and then the others. In  this particular example a correct order of publication/migration can be this:

1. countries
2. customers
3. products
4. orders
5. orders-products

![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder15.jpg)