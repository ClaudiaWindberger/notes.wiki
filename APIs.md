You can also request data from an external source.
APIs - or Application Programming Interfaces - are tools that computers use to communicate with one another.
Most web APIs transfer data in a format called JSON. JSON stands for JavaScript Object Notation.

#GET DATA WITH JSON and jQUERY - getJSON()
JSON is nothing more than object properties and their current values, sandwiched between a { and a }

Example: Get data from the codecamp cat photo API
```js
$("#getMessage").on("click", function(){
    $.getJSON("/json/cats.json", function(json) {
        $(".message").html(JSON.stringify(json));
    });
});
```