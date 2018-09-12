# Add an MVC Element
To create MVC Elements you have to create 3 files:
* a model
* a view
* a controller

Let's create a simple "Customers" entity.
Refer to Laravel documentation to scaffold the migration file
https://laravel.com/docs/5.5/migrations#generating-migrations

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
            $table->string('name', 128);
            $table->string('company', 128);
            $table->string('email', 128);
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
        Schema::dropIfExists('customers');
    }
}
```