Link to a js file and include jquery before closing body tag
```js
<script src='https://code.jquery.com/jquery-3.1.0.min.js'></script>
<script src='js/main.js'></script>
```

# Call a function when the page is ready
```js
function main(){
}

$(document).ready(main);
```
OR
```js
$(document).ready(function() {
    jQuery magic;
});
```

# Define a variable and select a class
It is a common convention to name variables that hold jQuery selectors with a dollar sign $.
```js
  var $skillset = $(".skillset");
```
But also normal variables are possible
```js
var lucky = 7;
var name = "Codecademy";
```
Select multiple classes
```js
$(".pink, .red").fadeTo("slow", 0);
```

# Hide, show and toggle elements
```js
$('.my-selector').hide();
```

```js
$('.example-class').show();
```

```js
$('example-class').toggle();
```

## Toggle a class
Second selector doesn't have a "." or "#"
```js
$('.example-class').toggleClass('active')
```

## SlideToggle
Animates the entry
```js
$('.example-class').slideToggle(400);
```

# Fade
## FadeIn / fadeOut
```js
$('.example-class').fadeIn(400);
```
Within fadeIn's parentheses, we can specify how long we want the fade to last in milliseconds. 400 (0.4secs) is the default.

## FadeTo
Fades to a certain opacity
```js
fadeTo('fast', 0.25);
```

# slideDown / slideUp / slideToggle
```js
$('div').slideDown("slow");
```
!Note: slideToggle handy for opening menu

# Animate
The .animate() effect takes two inputs: the animation to perform, and the time in which to perform the animation. 
Find first div and move it to right
```js
$('div').animate({left:'+=10px'},500);
```
The += bit is just a shorthand for "take the existing number and add ten to it.

# Events
## Click
```js
$('.example-class').on('click', function() {
  // execute the code here when .example-class is clicked.
});
```
## Mouseenter / mouseleave
```js
$('div').mouseenter(function() {
    $('div').hide();
});
```
## Hover
```js
$("div").hover(function(){
    $(this).addClass("red");
});
```
Different functions for hover (have a mouseenter/mouseleave effect). Separate the functions with ","
```js
$("div").hover(
    function(){
        $(this).addClass("active");
    },
    function(){
        $(this).removeClass("active");
    }
);
```

## dblclick
```js
$("div").dblclick(function(){
    $(this).fadeOut("fast");
}); 
```

## keyDown / keyUp
```js
$(document).keydown(function(){
  $("div").animate({left:"+=10px"}, 500);
});
```

Perform different actions based on which key was pressed
```js
$(document).keydown(function(key) {
        switch(parseInt(key.which)) {
			// Left arrow key pressed
			case 37:
				$('img').animate({left: "-=10px"}, 'fast');
				break;
			// Up Arrow Pressed
			case 38:
				$('img').animate({top: "-=10px"}, 'fast');
				break;
			// Right Arrow Pressed
			case 39:
				$('img').animate({left: "+=10px"}, 'fast');
				break;
			// Down Arrow Pressed
			case 40:
				$('img').animate({top: "+=10px"}, 'fast');
				break;
		}
	});
```
!Note: key.which returns which key was pressed

### event.which
```js
$("input").keydown(function(event){ 
    $("div").html("Key: " + event.which);
});
```

# This
We can select the specific element we clicked on with the jQuery selector $(this).
```js
$('.example-class').on('click', function() {
  $(this).toggleClass('active');
});
```

# Next
Select elements that are next to another element. Hide item two when clicking on item one:
```html
<div class='item-one'> ... </div>
<div class='item-two'> ... </div>
```
```js
$('.item-one').next().hide();
```

# Change text of an element
```js
$('.my-selector').text('Hello world!');
```

# Create new HTML element
Define a variable but instead of assigning it to element, create new element
```js
$p = $("<p>I'm a new paragraph!</p>");
```

## Inserting newly created element
.append() inserts the specified element as the last child of the target element. .prepend() inserts the specified element as the first child of the target element.
```js
$(".info").append("<p>Stuff!</p>");
$(".info").prepend("<p>Stuff!</p>");
```

## Add before or after a specific element
(not as child)
```js
$('target').after('<tag>To add</tag>');
```

# Move elements around
Move the paragraph after the div
```js
var $paragraph = $("p"); // existing element
$("div").after($paragraph); // Move it!
```

Another way of doing this is appendTo
Move your target2 element from your left-well to your right-well.
```js
$("#target4").appendTo("#left-well");
```

# Empty and remove an element
.empty() deletes an element's content and all its descendants. 
.remove() deletes the element itself.
```js
.remove($paragraph);
```

# Clone an element
For example, if we wanted to copy target2 from our left-well to our right-well, we would use:
```js
$("#target2").clone().appendTo("#right-well");
```

# Add and remove class
```js
$("#text").addClass("highlighted");
```
You aren't selecting anything, you are modifying your element. This means that you do not need # or . before your class.

## Toggle class
```js
$("#text").toggleClass("highlighted");
```

# Changing style
## Changing width / height
```js
$("div").height("100px");
```

## Changing general CSS
```js
 $("div").css("background-color","#008800");
```

## Adjust properties of an element
Disable button (grey out)
```js
$("button").prop("disabled", true);
```

## Changing content
.html() can be used to set the contents of the first element match it finds.
```js
$('div').html("I love jQuery!");
```
.val() is used to get the value of form elements. Get the value of the first checked checkbox that jQuery finds:
```js
$('input:checkbox:checked').val();
```
Get the value of a users input and store it in a variable
```html
<form name="checkListForm">
	<input type="text" name="checkListItem"/>
</form>
```
```js
var toAdd = $("input[name=checkListItem]").val();
```

## Change an element that has been added with a function
You've created an element earlier (item):
```js
$(".list").append("<div class = "item">" + someVariable +"</div>");
```
Now you'd like to remove it, the usual way won't work:
$('.item').click(function() {
    $(this).remove();
});
It looks for elements when loading the document - at that time the element doesn't exist yet

For this, we'll need a new event handler: .on(). You can think of .on() as a general handler that takes the event, its selector, and an action as inputs.

### .on
```js
$(document).on('event', 'selector', function() {
    Do something!
});
```
So don't look for elements when loading document, look for it when clicking on the item
```js
$(document).on("click", ".item", function(){
    $(this).remove();
});
```

# Focus
An element has focus when we click on it or tab over to it. Often used for forms.
```html
<form>
   Name: <input type='text' name='name'></input>
</form>
```
```js
$("input").focus(function(){
     $(this).css("outline-color", "#FF0000");
});
```

# Targeting

## Targeting parent of an element
```js
$("#mydiv").parent().css("background-color", "red");
```

## Targeting child of an element
```js
$("#mydiv").children().css("color", "blue")
```

## Targeting specific child
```js
$(".target:nth-child(3)").addClass("animated bounce");
```

## Targeting even numbered elements
```js
$(".target:odd").addClass("animated shake");
```

# jQuery UI
A collection of widgets
include it:
```html
<link type="text/css" href="http://ajax.googleapis.com/ajax/libs/jqueryui/1.12.1/themes/base/jquery-ui.css" rel="stylesheet" />
<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.12.1/jquery-ui.min.js"></script>
```
## Explode
```js
$(this).effect("explode");
```

## Bounce
```js
$('div').effect('bounce', {times:2}, 200);
```

## Slide
The common slide effect would just be up and down
```js
$(this).effect("slide", {times:3}, 500);
```

## Accordion
Easy slide effect (for opening menu)
Already formated and ready
```js
$("#menu").accordion({collapsible: true, active: false});
```

## Draggable
```js
$("#car").draggable();
```

## Resizable
```js
$("div").resizable();
```

## Selectable
```js
$("ol").selectable();
```
Very useful on ol's

## Sortable
With drag and drop
```js
$("ol").sortable();
```

## Autocomplete
```html
<div class="ui-widget">
  <label for="tags">Tags: </label>
  <input id="tags">
</div>
```
```js
$( function() {
    var availableTags = [
      "Asp",
      "C",
      "C++",
      "Java",
      "JavaScript",
    ];
    $( "#tags" ).autocomplete({
      source: availableTags
    });
  } );
```

## Checkboxradio
formats all boxes
```js
$( function() {
    $( "input" ).checkboxradio();
  } );
```

## Datepicker
```html
<p>Date: <input type="text" id="datepicker"></p>
```
```js
$( function() {
    $( "#datepicker" ).datepicker();
  } );
```

## Dialog
Opens draggable and closable overlaying window
```html
<div id="dialog" title="Basic dialog">
  <p>This is the default dialog which is useful for displaying information. The dialog window can be moved, resized and closed with the 'x' icon.</p>
</div>
```
```js
$( function() {
    $( "#dialog" ).dialog();
  } );
```

## Menu
Transforms a list into nested menu
```html
<ul id="menu">
  <li><div>Books</div></li>
  <li><div>Clothing</div></li>
  <li><div>Electronics</div>
    <ul>
      <li><div>Car Hifi</div></li>
      <li><div>Utilities</div></li>
    </ul>
  </li>
  <li><div>Music</div>
    <ul>
      <li><div>Rock</div>
        <ul>
          <li><div>Alternative</div></li>
          <li><div>Classic</div></li>
        </ul>
      </li>
      <li><div>Jazz</div>
        <ul>
          <li><div>Freejazz</div></li>
          <li><div>Big Band</div></li>
          <li><div>Modern</div></li>
        </ul>
      </li>
      <li><div>Pop</div></li>
    </ul>
  </li>
</ul>
```
```js
$( function() {
    $( "#menu" ).menu();
  } );
```

## Slider
Can be moved
```html
<div id="slider"></div>
```
```js
  $( function() {
    $( "#slider" ).slider();
  } );
```

# Spinner
Click up and down to select a number
```html
<p>
  <label for="spinner">Select a value:</label>
  <input id="spinner" name="value">
</p>
```
```js
var spinner = $( "#spinner" ).spinner();
```

## Tabs
```html
<div id="tabs">
  <ul>
    <li><a href="#tabs-1">Nunc tincidunt</a></li>
    <li><a href="#tabs-2">Proin dolor</a></li>
  </ul>
  <div id="tabs-1">
    <p>Text1</p>
  </div>
  <div id="tabs-2">
    <p>Text2</p>
  </div>
</div>
```
```js
  $( function() {
    $( "#tabs" ).tabs();
  } );
```

## Tooltip
Information box when hovering over an element
```html
<p><label for="age">Your age:</label><input id="age" title="We ask for your age only for statistical purposes."></p>
```
```js
 $( function() {
    $( document ).tooltip();
  } );
```

