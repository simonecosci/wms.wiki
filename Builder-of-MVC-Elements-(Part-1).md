# MvcElements interface
The MvcElements controller allows developers to create all they need to scaffold the 3 (MVC) files and the migrations.

Our first goal is to obtain a simple application that manage 5 relational entities

* countries
* customers
* products
* orders
* orders-products

Our final database structure will look like this
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder.jpg)

Let's create a simple "products" table and the relative controller to manage it.

Open the Application -> Mvc Elements menu and create a new record.
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder1.jpg)
Add the fields you need to your Data Model grid
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder2.jpg)
Select which fields have to be shown in the main grid as column.
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder3.jpg)
and finally use "Operations" tabs to create the files.
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder4.jpg)
once the migration has been generated you can execute artisan command migrate

`php artisan migrate`

At this point you can add the relative voice menu.
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder5.jpg)
Save, Publish the menu and refresh the page. Now you can click the menu voice and manage your products
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder6.jpg)


