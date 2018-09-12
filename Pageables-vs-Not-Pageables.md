the boolean property "pageable" in the view tells WMS to paginate or not the results for all the queries for the related model.
`<script id="script-{{ $controllerName }}">
    app().controllers['{{ $controllerName }}'].run = function () {
        this.name = '{{ $controllerName }}';
        *this.pageable = true;*
        var $ctrl = this;
...
`
# Not Pageables
