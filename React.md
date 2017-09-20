In react we use JSX elements which are html elements within a JS file. If a JavaScript file contains JSX code, then that file will have to be compiled. That means that before the file reaches a web browser, a JSX compiler will translate any JSX into regular JavaScript.

# Basics
That means that a JSX element can be saved in a variable, passed to a function, stored in an object or array...

```js
const navBar = <nav>I am a nav bar</nav>;
```

```js
const myTeam = {
  center: <li>Benzo Walli</li>,
  powerForward: <li>Rasha Loa</li>,
  smallForward: <li>Tayshaun Dasmoto</li>,
  shootingGuard: <li>Colmar Cumberbatch</li>,
  pointGuard: <li>Femi Billon</li>
};
```

## Attributes
```js
const panda = <img src="images/panda.jpg" alt="panda" width="500px" height="500px" />;
```

## Nested elements
If it's more than one line it needs to be in brackets. It also must be wrapped in one overall element. In this case <a>.
```js
 const theExample = (
   <a href="https://www.example.com">
     <h1>
       Click me!
     </h1>
   </a>
 );
```

## Render react
The first argument is appended to whatever element is selected by the second argument.
```js
import React from 'react';
import ReactDOM from 'react-dom';

ReactDOM.render(<h1>Hello world</h1>, document.getElementById('app'));
```

### Passing a variable to render
```js
const toDoList = (
  <ol>
    <li>Learn React</li>
    <li>Become a Developer</li>
  </ol>
);

ReactDOM.render(
  toDoList, 
  document.getElementById('app')
);
```

## Class vs className
Class is a reserved word in JS so you need to use className
```js
<h1 className="big">Hey</h1>
```

## Self closing tags
Must include the /
```
 <br />
```

## Everything inside {} will be treated as regular JS
```js
ReactDOM.render(
  <h1>{2 + 3}</h1>,
  document.getElementById('app')
);
```

## Accessing variables from outside a JSX expression
```js
const name = 'Gerdo';
const greeting = <p>Hello, {name}!</p>;
```

### Accessing objects
It is very common to store attributes in objects:
```js
const pics = {
  panda: "http://bit.ly/1Tqltv5",
  owl: "http://bit.ly/1XGtkM3",
  owlCat: "http://bit.ly/1Upbczi"
}; 

const panda = (
  <img 
    src={pics.panda} 
    alt="Lazy Panda" />
);

const owl = (
  <img 
    src={pics.owl} 
    alt="Unimpressed Owl" />
);
```

## Event Listeners
```js
<img onClick={myFunc} />
```

## Conditional Statements
NOTE: You can not inject an if statement into a JSX expression.
Write the if statement outside the expression:

```js
const pics = {
  kitty: 'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-kitty.jpg',
  doggy: 'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-puppy.jpeg'
};
let img;

// if/else statement begins here:
if (coinToss() === 'heads') {
  img = <img src={pics.kitty} />;
} else {
  img = <img src={pics.doggy} />;
}
```
OR A MORE COMPACT WAY:
```js
const img = <img src={pics[coinToss() === 'heads' ? 'kitty' : 'doggy']} />;
```
IF THERE IS NO ELSE IF:
If condition is true it will run, else won't do anything
```js
const tasty = (
  <ul>
    <li>Applesauce</li>
    { !baby && <li>Pizza</li> }
    { age > 15 && <li>Brussels Sprouts</li> }
    { age > 20 && <li>Oysters</li> }
    { age > 25 && <li>Grappa</li> }
  </ul>
);
```

## Maps
Retrieve information from an array:
```js
const strings = ['Home', 'Shop', 'About Me'];
const listItems = strings.map(string => <li>{string}</li>);
<ul>{listItems}</ul>
```