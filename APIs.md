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

Each object in our JSON array contains an imageLink key with a value that is the URL of a cat's image.
When we're looping through these objects, let's use this imageLink property to display this image in an img element.

```js
    $("#getMessage").on("click", function() {
      $.getJSON("/json/cats.json", function(json) {
        var html = "";
        json.forEach(function(val) {
           html += "<div class = 'cat'>";
           html += "<img src = '" + val.imageLink + "' " + "alt='" + val.altText + "'>";
           html += "</div>";
        });
        $(".message").html(html);
      });
    });
```

##Filter data before displaying
If we don't want to render every cat photo we get from our Free Code Camp's Cat Photo JSON API, we can pre-filter the json before we loop through it.

Let's filter out the cat whose "id" key has a value of 1.
```js
json = json.filter(function(val) {
  return (val.id !== 1);
});
```

#GET GEOLOCATION DATA
The navigator will get our user's current longitude and latitude.
```js
if (navigator.geolocation) {
  navigator.geolocation.getCurrentPosition(function(position) {
    $("#data").html("latitude: " + position.coords.latitude + "<br>longitude: " + position.coords.longitude);
  });
}
```