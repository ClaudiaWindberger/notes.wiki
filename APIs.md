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

Now that we're getting data from a JSON API, let's display it in our HTML.
We can use the .forEach() method to loop through our data and modify our HTML elements.
First, let's declare an html variable with var html = "";.
Then, let's loop through our JSON, adding more HTML to that variable. When the loop is finished, we'll render it.

```js
$("#getMessage").on("click", function() {
      $.getJSON("/json/cats.json", function(json) {

        var html = "";

        json.forEach(function(val) {
          var keys = Object.keys(val);
          html += "<div class = 'cat'>";
          keys.forEach(function(key) {
            html += "<strong>" + key + "</strong>: " + val[key] + "<br>";
          });
          html += "</div><br>";
        });

        $(".message").html(html);
      });
    });
```