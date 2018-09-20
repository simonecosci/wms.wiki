Now create a "customers" table and an "orders" table.

Customers will have a simple structure like this
* id
* name
* email
* enabled
* birthdate

and Orders will look something like this
* id
* customer_id
* number

**Customers** table creation is simple and you can follow the **"Products"** example.
In Orders you have also to create a relation between its **customer_id** column and the **customers** table. 
To do it, simply use the "Relations" tab and specify the parameters.
![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder7.jpg)
In the columns of the grid you can specify the field "customer.name" which will refer to the related customer on the name property and in this case, in the template you have to use this syntax :

`#: customer ? customer.name : '' #`

![](http://www.simonecosci.com/storage/app/media/SS-MVC-Builder8.jpg?_)
