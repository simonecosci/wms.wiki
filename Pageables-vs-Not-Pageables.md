the boolean property **"pageable"** in the view tells WMS to paginate or not the results for all the queries for the related model.
eg.
```javascript
    app().controllers['customers'].run = function () {
        this.name = 'customers';
        this.pageable = true;
        var $ctrl = this;
...
```
If a database table will have more then 200/300 records is better to paginate the results otherways all records will be returned and the interface can decrease in performance.
Normaly 50 records per page are returned but you can increase this by adding
```javascript
 this.pageSize = 100; 
```
## Not Pageables
html markup for elements which refer to **Not Pageables** controllers can be displayed as html *select* element
```html
<select name="country_id" data-bind="value:country_id"></select>
```
and the relative field have to define which controller will be queried
```javascript
            ...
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
```
## Pageables
Pageables element have to use the ***Chooser*** widget, which is another grid to lookup and filter and finally select one element in a milion of records.
Markup for the chooser is simple and uses a partial view.
```html
<tr>
    <th>
        <label for="customer_id">Customer</label>
    </th>
    <td>
        @include('chooser', [ 'field' => 'customer_id' ])
    </td>
</tr>
```
in the field we have to tell WMS where to grab data
```javascript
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
```

In this case we are telling WMS that we want to grab data form customers controller with a grid which will display first_name, last_name and email in the columns for filtering and result have to be sorted for (first) first_name and in case of same name for last_name ascending.
The result will be a dropdown grid where you can easily choose between a lot of records.

![](http://www.simonecosci.com/storage/app/media/SS-Chooser.JPG)
