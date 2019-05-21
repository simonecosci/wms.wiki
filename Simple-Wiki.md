# How to create a simple Wiki or Content Editor 
Let's create a simple content html page editor 

First create a database table to handle these fields.
* name (will be in the fragment of the url)
* title (title of the page)
* order (order in the menu)
* visible (flag)
* content (html of the page)

Create the migration first using this command

`php artisan make:migration create_pages_table --create=pages`

and edit the migration

`database/migrations/<date>_create_pages_table.php`
```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreatePagesTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('pages', function (Blueprint $table) {
            $table->engine = 'InnoDB';
            $table->increments('id');
            $table->string('name', 128);
            $table->string('title', 255);
            $table->integer('order');
            $table->boolean('visible');
            $table->text('content');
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
        Schema::dropIfExists('pages');
    }
}
```
Then run the migration

`php artisan migrate`

## Create the admin environment
We have to create the window to manage the web pages.

Create the Model
`app/Models/Page.php`
```php
<?php
namespace App\Models;

use App\Models\Common\CrudModel;

class Page extends CrudModel {

    protected $table = 'pages';
    protected $fillable = [
        'name',
        'title',
        'order',
        'visible',
        'content'
    ];   
}
```
Create the Controller
`app/Http/Controllers/Admin/PagesController.php`
```php
<?php

namespace App\Http\Controllers\Admin;

use App\Http\Controllers\Common\CrudController;
use App\Models\Page;

class PagesController extends CrudController {

    public function __construct(Page $model) {
        $this->model = $model;
    }

}
```
Create the View
`resources/views/admin/pages.blade.php`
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
            <tr>
                <th>
                    <label for="title">Title</label>
                </th>
                <td>
                    <input type="text" class="k-textbox" name="title" required="required" data-bind="value:title">
                </td>
            </tr>
            <tr>
                <th>
                    <label for="order">Order</label>
                </th>
                <td>
                    <input type="text" name="order" required="required" data-bind="value:order">
                </td>
            </tr>
            <tr>
                <th>
                    <label for="visible">Visible</label>
                </th>
                <td>
                    <input type="checkbox" name="visible" data-bind="checked:visible">
                </td>
            </tr>
            <tr>
                <th>
                    <label for="content">Content</label>
                </th>
                <td>
                    <textarea style="height: 400px"  class="k-textbox" name="content" required="required" data-bind="value:content"></textarea>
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
        var fields = {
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
                },
                title: {
                    type: "string",
                    validation: {
                        required: true
                    }
                },
                order: {
                    type: "numeric",
                    validation: {
                        required: true
                    }
                },
                visible: {
                    defaultValue: true,
                    type: "boolean",
                    validation: {
                        required: false
                    }
                },
                content: {
                    type: "string",
                    validation: {
                        required: true
                    }
                }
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
                    field: "name",
                    title: "Name"
                }, {
                    field: "title",
                    title: "title"
                }];
        this.createUI({
            title: "Pages",
            fields: fields,
            columns: columns,
            onView: function (container, model) {
                app().createWidgets($ctrl.name, container, model);
                container.find("[name=order]").kendoNumericTextBox({
                    enable: false,
                    format: "n0",
                    min: 1
                });
                var text = container.find("[name=content]");
                text.kendoEditor(app().ui.editor.EMPTY);
                $(text.data("kendoEditor").body).attr("contenteditable", false);
            },
            onEdit: function (container, model) {
                container.find("[name=content]").kendoEditor(app().ui.editor.FULL);
                container.find("[name=order]").kendoNumericTextBox({
                    format: "n0",
                    min: 1
                });
            }
        });

    };
</script>
```
## Create the public interface

Create the public view
`resources/views/page.blade.php`
```html
@extends('layouts.app', ['title' => $page->title])

@section('content')
<style scoped>
    aside {
        margin-top: 20px;
    }
</style>
<div class="container">
    <main class="row">
        <section class="col-sm-9">
            <h1>{{ $page->title }}</h1>
            <article>{!! $page->content !!}</article>
        </section>
        <aside class="menu col-sm-3">
            <ul>
                @foreach($pages as $item)
                <li>
                    <a href="/{{ $item->name }}" title="{{ e($item->title) }}">{{ $item->title }}</a>
                </li>
                @endforeach
            </ul>
        </aside>
    </main>
</div>
@endsection    
```

Append the route **at the end** of the file 
`routes/web.php`
```php
...
Route::get('/{name}', function ($name) {
    $page = App\Models\Page::whereName($name)->firstOrFail();
    $pages = App\Models\Page::whereVisible(true)
            ->orderBy('order')
            ->get(['name', 'title', 'order']);
    return view('page', compact('page', 'pages'));
});

```
Now login the admin system and create a new page

![](http://www.simonecosci.com/storage/app/media/SS-Pages.jpg)

See the public result navigating the url

`http://localhost/<name>`

![](http://www.simonecosci.com/storage/app/media/SS-Pages2.jpg)

My Personal website has been built using this tool in 5 minutes

![http://www.simonecosci.com/](http://www.simonecosci.com/storage/simonecosci_website_ss1.JPG)
![http://www.simonecosci.com/](http://www.simonecosci.com/storage/simonecosci_website_ss2.JPG)