#GENERAL
Linking a CSS sheet
```html
<link href="/style.css" type="text/css" rel="stylesheet">
```
Rel describes the relationship between files

#CSS colours
##HSL Colours
New in CSS3. Set color between 0 and 360 (color wheel), saturation and whitness
```css
h1 {
  color: hsl(182, 20%, 50%);
}
```

##Colour transparency
Use rgba instead of rgb
```css
h1 {
  color: rgba(123, 88, 9, 0.5);
}
```
Fallback if browser doesn't support rgba:
```css
h1 {
  color: rgb(22, 34, 88);
  color: rgba(22, 34, 88, 0.4);
}
```
#CSS fonts

##Google fonts
```css
  <link href="https://fonts.googleapis.com/css?family=Raleway" type="text/css" rel="stylesheet" >
```
```html
h1 {
  font-family: Raleway, Georgia, serif;
}
```

##em
Ems are a relative unit of measurement. They change the size of text relative to the parent element's size of text
```css
p {
  font-size: 1.3em;
}
```

##%
The default size of text in web browsers is 16px. When percentages are used, they set the size of text relative to this default size. 
```css
p {
  font-size: 150%;
}
```

##Word spacing / letter spacing
```css
h1 {
  word-spacing: 0.3em;
}
```

#Specific targeting
All <p> with class breaking
```css
p.breaking {
  line-height: 1.3em;
}
```

##Target specific children
Target only fifth
```css
li:nth-child(5) {
    color: green;   
}
```

Target all except first five
```css
li:nth-child(n+6) {
    color: green;   
}
```

Target only first five
```css
li:nth-child(-n+5) {
    color: green;   
}
```

#Center align with margin auto
Only possible if div has a set width

#Difference between visablity:hidden and display:none
An element with display: none will be completely removed from the web page. An element with visibility: hidden, however, will not be visible on the web page, but the space reserved for it will.

#Default Box-sizing
In CSS, the box-sizing property controls the type of box model the browser should use when interpreting a web page.

The default value of this property is content-box. This is the same box model that is affected by border thickness and padding.
![](https://s3.amazonaws.com/codecademy-content/courses/web-101/htmlcss1-diagram__contentbox.svg)

Fortunately, we can reset the entire box model and specify a new one: border-box.
```css
* {
  box-sizing: border-box;
}
```
![](https://s3.amazonaws.com/codecademy-content/courses/web-101/htmlcss1-diagram__borderbox.svg)

#Position
Default is static

##Relative
Allows to set position (top, bottom etc) in relation to original position

##Absolute
All other elements on the page will ignore the element and act like it is not present on the page.

##Fixed
Will always stay on same position on screen (if user scrolls)

#Float
Need to specify width of div

#Clear
Setting the clear property of an element lets you specify how elements should behave when they bump into each other on the page. 

left - the left side of the element will not touch any other element within the same containing element.
right - the right side of the element will nottouch any other element within the same containing element.
both - neither side of the element will touch any other element within the same containing element.
none - the element can touch either side.

For example you float an image left but it then affects the positioning of another div (for example text now moves to the right of the image). Clear it to still have the text separated on its own line - no floating elements allowed around the text.
```css
img {
    float: left;
}

p.clear {
    clear: both;
}
```

#Images
By default images are inline -> to change their behaviour must be changed to inline-block

##Background positioning
```css
background-position: right center;
```
Combine url repeat and position
```css
p {
  background: url("#") no-repeat right center;
}
```

##Background-size
Cover: fills out container completely
Contain: Expands to full width (but maybe not hight)

##Background-attachment
Define if image moves when user is scrolling (scroll or fixed)

##Background gradient
```css
 background-image: -webkit-linear-gradient(#666CCC, #BC1324);
```

#Tables
For easy styling use tbody, thead, tfoot