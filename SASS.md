Sass can't be directly interpreted by your browser, so it must first be converted, or compiled, to CSS before the browser can directly understand it.

**sass input.scss output.css**

# Nesting Selectors
```sass
.parent {
  color:blue;
  .child {
    font-size: 12px;
  }
}
```
Equivalent CSS:
```css
.parent{
  color: blue;
}
.parent .child{
  font-size: 12px;
}
```
# Nesting Properties
```sass
.parent{
  font: {
    family: Roboto, sans-serif;
    size: 12px;
    decoration: none;
  } 
}
```

Equivalent CSS:
```css
.parent {
  font-family: Roboto, sans-serif;
  font-size: 12 px;
  font-decoration: none;
}
```

# Assign identifier to a value
(color, px, number, string, bolean)

At the top of the scss file:
```sass
$egg-white: rgba(255, 255, 255,0.3);
```

Reference as:
```sass
background-color: $egg-white;
```

# Assign Lists and Maps to a value

Lists can be separated by spaces or commas:
```sass
$standard-border: 4px solid black;
Helvetica, Arial, sans-serif;
```
You can also create a list mad up of lists (MAP):
```sass
(key1: value1, key2: value2)
```




# Pseudo elements
& specifies where a parent selector should be inserted:

```sass
.class{
  &:hover{
    @include transform (rotatey(-180deg));
  }
}
```

Equivalent CSS:
```css
.class:hover{
  transform: rotatey(-180deg);
}
```

Or just use it for different class name variations:
```sass
.btn{
    color:black;
    &-info{
        color:white;
    }
}
```

# MIXINs
Lets you make groups of CSS that you want to reuse:

```sass
@mixin backface-visibility {
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  -moz-backface-visibility: hidden;
  -ms-backface-visibility: hidden;
  -o-backface-visibility: hidden;
}
```

```sass
.notecard{
.front, .back {
    width: 100%;
    height: 100%;
    position: absolute;

    @include backface_visibility;
  }
}
```

Equivalent CSS:
```css
.notecard .front, .notecard .back {
  width: 100%;
  height: 100%;
  position: absolute;

   backface-visibility: hidden;
  -webkit-backface-visibility: hidden; 
  -moz-backface-visibility: hidden;
  -ms-backface-visibility: hidden;
  -o-backface-visibility: hidden;
}
```
## @content - allow to pass a content block
Helpful with media queries - define it only once.
```sass
@mixin media($width) {
  @media only screen and (max-width: $width) {
    @content;
  }
}

@include media(320px) {
  background: red;
}
```


## Storing values in maps
Example: store breakpoints
```sass
$breakpoints: (
   's': 575px,
   'm': 768p,
);
```

Retrieve values:
```sass
@mixin mq ($break) {
   $value: map-get ($breakpoints, $break);
   $m: map-get ($breakpoints, 'm');

   @if $value < $s {
   @media (max-width: $value){
      @content;
      }
   }
   @else { 
   @media (min-width: $value){
      @content;
      }
   }
}
```

## Define the value later
```sass
@mixin backface-visibility($visibility) {
  backface-visibility: $visibility;
  -webkit-backface-visibility: $visibility;
  -moz-backface-visibility: $visibility;
  -ms-backface-visibility: $visibility;
  -o-backface-visibility: $visibility;
}
```

```sass
@include backface-visibility(hidden);
```

## Define a default value
```sass
@mixin backface-visibility($visibility: hidden) {
   backface-visibility: $visibility;
  -webkit-backface-visibility: $visibility;
  -moz-backface-visibility: $visibility;
  -ms-backface-visibility: $visibility;
  -o-backface-visibility: $visibility;
}
```

## Define more than one argument
```scss
@mixin dashed-border($width, $color: #FFF) {
  border: {
     color: $color;
     width: $width;
     style: dashed;
  }
}
```
You can then choose only the width and leave default color, define both or overwrite the default color:
```scss
@include dashed-border(3px);
```

```scss
@include dashed-border(3px, green);
```

```scss
@include dashed-border(color: purple, width: 5px); 
```

## Choose the arguments from a list
```scss
@mixin stripes($direction, $width-percent, $stripe-color, $stripe-background: #FFF) {
  background: repeating-linear-gradient(
    $direction,
    $stripe-background,
    $stripe-background ($width-percent - 1),
    $stripe-color 1%,
    $stripe-background $width-percent
  );
}
```
```scss
$stripe-properties: to bottom, 15%, blue, white;
```

```scss
.definition {
    @include stripes($stripe-properties...);
  }
```
## String Interpolation
Insert piece of string (f.e. to use in file name)
```scss
@mixin photo-content($file) {
  content: url(#{$file}.jpg); //string interpolation
  object-fit: cover;
}
```
```scss
.photo { 
  @include photo-content('titanosaur');
  }
```
Equivalent CSS:
```css
.photo { 
  content: url(titanosaur.jpg);
}
```
## & Selector
Same as usual
```scss
@mixin text-hover($color){
  &:hover {
      color: $color; 
  }
}
```
```scss
  .word { //SCSS: 
    display: block; 
    text-align: center;
    position: relative;
    top: 40%;
    @include text-hover(red);
  }
```
Equivalent CSS:
```css
  .word{ 
    display: block;
    text-align: center;
    position: relative;
    top: 40%;
  }
  .word:hover{
    color: red;
  }
```

# FUNCTIONS AND OPERATIONS

## Define functions
note: you can set a default value for a variable
```sass
@function divide($a, $b: $max-width) {
  @return ($a / $b);
}

.test{
  line-height: divide(32px, 16px);
}
```

## Fade-out / Fade-in
```scss
$color: rgba(39, 39, 39, 0.5);
$amount: 0.1;
$color2: fade-out($color, $amount);
```
## Mathematical functions
```css
color: red + blue;
```
Note: % is the remainder so 9%2 = 1
```css
height: $width/6;
```

## Each Loops
Each loops in Sass iterate on each of the values on a list.
```scss
$list: (orange, purple, teal);
```
```scss
@each $item in $list {
  .#{$item} {
    background: $item;
  }
}
```
item is set to each item in list - so it's just a placeholder

Also more values are possible:
```sass
$themes: (
   'light': #fff,
   'dark': #000,
);
```

```sass
@each $theme, $color in $themes {
   .icn-#{$theme} {
   color: $color;
   }
}
```

## For Loops
For loops in Sass can be used to style numerous elements or assigning properties all at once.
```scss
$total: 10; //Number of .ray divs in our html
```
```scss
@for $i from 1 through $total {
  .box#{$i} {
    background: blue;
   }
}
```
Would set .box-1, .box-2 etc to blue - the from value gets assigned to $i and increased until it reaches through value.

## If
```scss
width: if( $condition, $value-if-true, $value-if-false);
```
## Elseif
```scss
@mixin deck($suit) {
 @if($suit == hearts || $suit == spades){
   color: blue;
 }
 @else-if($suit == clovers || $suit == diamonds){
   color: red;
 }
 @else{
   //some rule
 }
}
```
# BEST PRACTICES
File structure
![](https://s3.amazonaws.com/codecademy-content/courses/Sass/sass_structure.svg)

## Importing other SCSS files
Use @import rule to to include other SCSS and Sass files.

Typically, all imported SCSS files are imported into a main SCSS file which is then combined to make a single CSS output file.

The main/global SCSS file has access to any variables or mixins defined in its imported files. 

```scss
@import "helper/placeholders";
```
Partials files must start with "_"
Above code imports the file "_placeholders" from the folder "helper"

Note: If the import has media queries it will behave as normal CSS import

## Extend
Instead of giving an element two classes in the HTML. For example you have .btn and then different variations that share all values of btn.

```scss
.lemonade {
  border: 1px yellow;
  background-color: #fdd;
}
.strawberry {
  @extend .lemonade;
  border-color: pink;
}
```
## Placeholder classes
If you never use it in the HTML - just use it for extend
```scss
 %drink {
    font-size: 2em;
    background-color: $lemon-yellow;
 }

 .lemonade {
  @extend %drink;
  //more rules
 }
```

# Debugging
To make debugging easier, include error cases in your ifs
```sass
@if $value == NULL {
   @error "not a valid breakpoint name";
}
```
If you replace with @warning the CSS will still work but will output the warning in the console

# Sourcemaps
Once enabled in Chrome dev tools you see what scss file the classes are in - by clicking on it you can open it straight there