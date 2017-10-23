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

## Keys in lists
keys don't do anything that you can see! React uses them internally to keep track of lists. If you don't use keys when you're supposed to, React might accidentally scramble your list-items into the wrong order.

Not all lists need to have keys. A list needs keys if either of the following are true:
1. The list-items have memory from one render to the next. For instance, when a to-do list renders, each item must "remember" whether it was checked off. The items shouldn't get amnesia when they render.
2. A list's order might be shuffled. For instance, a list of search results might be shuffled from one render to the next.

```js
<ul>
  <li key="li-01">Example1</li>
  <li key="li-02">Example2</li>
  <li key="li-03">Example3</li>
</ul>
```

## Keys in loops
```js
const peopleLis = people.map((person, i) => <li key={'person_' + i}>{person}</li>);
```

# Components
Get the React library (needed to use JSX):
```js 
import React from 'react';
import ReactDOM from 'react-dom';
```

## Create a component class
It must have a render and a return
```js
class Random extends React.Component {
  render() {
    const n = Math.floor(Math.random()*10+1);
    return <h1>The number is {n}!</h1>;
  }
}
```
!!!Component class variable names must begin with capital letters!!!

## Create a component instance
This will call the render method of the component class above.
```js
ReactDOM.render(
	<Random />, 
	document.getElementById('app')
);
```

## Use this in combination with get
```js
class IceCreamGuy extends React.Component {
  get food() {
    return 'ice cream';
  }
  render() {
    return <h1>I like {this.food}.</h1>;
  }
}
```

## Use event listeners in components
```js
class MyClass extends React.Component {
  myFunc() {
    alert('Stop it.  Stop hovering.');
  }
  render() {
    return (
      <div onHover={this.myFunc}>
      </div>
    );
  }
}
```

## Render a component within another component
```js
class OMG extends React.Component {
  render() {
    return <h1>Whooaa!</h1>;
  }
}

class Crazy extends React.Component {
  render() {
    return <OMG />;
  }
}
```

## Use a variable from a different file
If your filepath doesn't have a file extension, then ".js" is assumed. So the above example could be shortened so .js wouldn't be necessary.

Export in one file (just add the word export before the existing class/const etc)
```js
export const faveManifestos = {
  futurist: 'http://bit.ly/1lKuB2I',
  SCUM:     'http://bit.ly/1xWjvYc',
  cyborg:   'http://bit.ly/16sbeoI'
};

export const alsoRan = 'TimeCube';
```
And import in the other
```js
import { faveManifestos, alsoRan } from './Manifestos';
```

## Props - Pass information to a component
A component's props is an object. It holds information about that component. Everything that isn't a string needs to go in {}
```js
<Greeting name="Frarthur" town="Flundon" age={2} haunted={false} />
```

### Display passed information
Include this.props.name-of-information in that component class's render method's return statement.
```js
class Greeting extends React.Component {
  render() {
    return <h1>Hi there, {this.props.firstName}!</h1>;
  }
}

ReactDOM.render(
  <Greeting firstName='Groberta' />, 
  document.getElementById('app')
);
```

### Pass information from one component to another
Export the component (greeting.js):
```js
import React from 'react';


export class Greeting extends React.Component {
  render() {
    return <h1>Hi there, {this.props.name}!</h1>;
  }
}
```
And import in the other file (app.js):
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { Greeting } from './Greeting';

class App extends React.Component {
  render() {
    return (
      <div>
        <h1>
          Hullo and, "Welcome to The Newzz," "On Line!"
        </h1>
        <Greeting name="name" />
        <article>
          Latest newzz:  where is my phone?
        </article>
      </div>
    );
  }
}

ReactDOM.render(
  <App />, 
  document.getElementById('app')
);
```

### Use this information for decisions
```js
export class Greeting extends React.Component {
  render() {
  	if (this.props.signedIn == false) {
  	  return <h1>GO AWAY</h1>;
  	} else {
  	  return <h1>Hi there, {this.props.name}!</h1>;
  	}
  }
}
```
```js
import { Greeting } from './Greeting';

class App extends React.Component {
  render() {
    return (
      <div>
        <h1>
          Hullo and, "Welcome to The Newzz," "On Line!"
        </h1>
        <Greeting name="Alison" signedIn={false} />
        <article>
          Latest:  where is my phone?
        </article>
      </div>
    );
  }
}
```

## Use event handlers in component classes
Define it first in a class, then you can render it:
```js
class Example extends React.Component {
  handleEvent() {
    alert(`I am an event handler.
      If you see this message,
      then I have been called.`);
  }

  render() {
    return (
      <h1 onClick={this.handleEvent}>
        Hello world
      </h1>
    );
  }
}
```
!!! Note: onClick is just an attribute name, it doesn't do anything 

## this.props.children
So far, all of the components that you've seen have been self-closing tags, such as <MyComponentClass />. They don't have to be! You could write <MyComponentClass></MyComponentClass>, and this.props.children would return everything in between <MyComponentClass> and </MyComponentClass>.

```js
class BigButton extends React.Component {
  render() {
    console.log(this.props.children);
    return <button>Yo I am big</button>;
  }
}

<BigButton>
  I am a child of BigButton.
</BigButton>
```

If a component has more than one child between its JSX tags, then this.props.children will return those children in an array. However, if a component has only one child, then this.props.children will return the single child, not wrapped in an array.

## defaultProps
Display a default message if no information gets passed
```js
class Example extends React.Component {
  render() {
    return <h1>{this.props.text}</h1>;
  }
}

Example.defaultProps = { text: 'yo' };
```

## State
Unlike props, a component's state is not passed in from the outside. A component decides its own state.
```js
constructor(props) {
    super(props);
    this.state = { mood: 'decent' };
  }
```
Constructor and super are both features of ES6, not unique to React. Components always have to call super in their constructors to be set up properly.

### Access a state
Just like this.props, you can use this.state from any property defined inside of a component class's body.
```js
render() {
    return (
      <h1>
        I am feeling {this.state.mood}!
      </h1>
    );
  }
```

### Update a state
```js
constructor(props) {
  	super(props);
    this.state = {
      mood:   'great',
      hungry: false
    };
  }
```
Now, let's say that <Example /> were to call:
```js
this.setState({ hungry: true });
```
After that call, here is what <Example />'s state would be:
```js
{
  mood:   'great',
  hungry: true
}
```

The most common way is to setState from another function
```js
class Example extends React.Component {
  constructor(props) {
    super(props);
    this.state = { weather: 'sunny' };
    this.makeSomeFog = this.makeSomeFog.bind(this);
  }

  makeSomeFog() {
    this.setState({
      weather: 'foggy'
    });
  }
}
```
Due to the way that event handlers are bound in JavaScript, whenever you define an event handler that uses this, you need to add this.methodName = this.methodName.bind(this) to your constructor function.

### Render a state
Any time that you call this.setState(), this.setState() AUTOMATICALLY calls .render() as soon as the state has changed.

That is why you can't call this.setState() from inside of the .render() method! this.setState() automatically calls .render(). If .render() calls this.setState(), then an infinite loop is created.

# Examples
## Pass props from a stateful component to a stateless component
A stateful parent component passes down a prop to a stateless, child component
child.js:
```js
import React from 'react';

export class Child extends React.Component{
    render() {
    return <h1>Hey, my name is {this.props.name}!</h1>;
  }
}
```

parent.js:
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { Child } from './Child'

class Parent extends React.Component{
  	constructor(props){
      super(props);
      this.state = { name: 'Frarthur' };
    }
    render() {
    return <Child name={this.state.name} />;
  }
}

ReactDOM.render(
	<Parent />,
  document.getElementById('app')
);
```

## Props vs state
A React component should use props to store information that can be changed, but can only be changed by a different component.

A React component should use state to store information that the component itself can change.

## Child Components Update Their Parents' state
A stateful parent component passes down an event handler to a stateless, child component. The child component then uses that event handler to update its parent's state.
child.js
```js
import React from 'react';

export class Child extends React.Component {
  constructor(props) {
    super(props);
    
    this.handleChange = this.handleChange.bind(this);
  }

  handleChange(e) {
    const name = e.target.value;
    this.props.onChange(name);
  }

  render() {
    return (
      <div>
        <h1>
          Hey my name is {this.props.name}!
        </h1>
        <select id="great-names" onChange={this.handleChange}>
          <option value="Frarthur">
            Frarthur
          </option>

          <option value="Gromulus">
            Gromulus
          </option>

          <option value="Thinkpiece">
            Thinkpiece
          </option>
        </select>
      </div>
    );
  }
}
```

parent.js
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { Child } from './Child';

class Parent extends React.Component {
  constructor(props) {
    super(props);

    this.state = { name: 'Frarthur' };
    
    this.changeName = this.changeName.bind(this);
  }
  
  changeName(newName) {
    this.setState({
      name: newName
    });
  }

  render() {
    return <Child name={this.state.name} onChange={this.changeName} />
  }
}

ReactDOM.render(
	<Parent />,
	document.getElementById('app')
);
```

## Child components update sibling components
A child component updates its parent's state, and the parent passes that state to a sibling component.
!!!NOTE Components should only have 1 job so the above example is not great. That's why we have this example.
You will have one stateless component display information, and a different stateless component offer the ability to change that information.

Split up the jobs between child and sibling, add the variable to sibling and display it:
child.js (nothing needs changing)
```js
import React from 'react';

export class Child extends React.Component {
  constructor(props) {
    super(props);

    this.handleChange = this.handleChange.bind(this);
  }

  handleChange(e) {
    const name = e.target.value;
    this.props.onChange(name);
  }

  render() {
    return (
      <div>
        <select
          id="great-names"
          onChange={this.handleChange}>

          <option value="Frarthur">Frarthur</option>
          <option value="Gromulus">Gromulus</option>
          <option value="Thinkpiece">Thinkpiece</option>
        </select>
      </div>
    );
  }
}
```

parent.js
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { Child } from './Child';
import { Sibling } from './Sibling';

class Parent extends React.Component {
  constructor(props) {
    super(props);

    this.state = { name: 'Frarthur' };

    this.changeName = this.changeName.bind(this);
  }

  changeName(newName) {
    this.setState({
      name: newName
    });
  }

  render() {
    return (
      <div>
        <Child 
          onChange={this.changeName} />
        <Sibling
          name={this.state.name}
          />
      </div>
    );
  }
}

ReactDOM.render(
  <Parent />,
  document.getElementById('app')
);
```

sibling.js
```js
import React from 'react';

export class Sibling extends React.Component {
  render() {
	var name = this.props.name;
    return (
      <div>
        <h1>Hey, my name is {name}!</h1>
        <h2>Dont you think {name} is the prettiest name ever?</h2>
        <h2>Sure am glad that my parents picked {name}!</h2>
      </div>
    );
  }
}
```

# Styles
## Inline styles
```js
<h1 style={{ color: 'red' }}>Hello world</h1>
```
The outer curly braces say, "everything between us should be read as JavaScript, not JSX."
The inner curly braces create a JavaScript object literal. They make this a valid JavaScript object.

## Style Object Variables
```js
import React from 'react';

const styles = {
  color: 'darkcyan',
  background: 'mintcream'
};

export class StyledClass extends React.Component {
  render() {
    return (
      <h1 style={styles}>
        Hello world
      </h1>
    );
  }
}
```
!!!NOTE In react styles are written in camelCase
```js
const styles = {
  marginTop:       "20px",
  backgroundColor: "green"
};
```

## Style variables
```js
const blue = 'rgb(139, 157, 195)';
const darkBlue = 'rgb(059, 089, 152)';
const lightBlue = 'rgb(223, 227, 238)';
const grey = 'rgb(247, 247, 247)';
const white = 'rgb(255, 255, 255)';

export const colorStyles = {
  blue: blue,
  darkBlue: darkBlue,
  lightBlue: lightBlue,
  grey: grey,
  white: white
};
```
And use them in different files:
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { colorStyles } from './facebookStyles';
```

## Separate Container Components From Presentational Component
If a component has to have state, make calculations based on props, or manage any other complex logic, then that component shouldn't also have to render HTML-like JSX.

Instead of rendering HTML-like JSX, the component should render another component. It should be that component's job to render HTML-like JSX.

A presentational component will always get rendered by a container component.

File for rendering:
```js
import React from 'react';


const GUINEAPATHS = [
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-1.jpg',
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-2.jpg',
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-3.jpg',
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-4.jpg'
];

export class GuineaPigs extends React.Component {

  render() {
    const src = this.props.src;
    return (
      <div>
        <h1>Cute Guinea Pigs</h1>
        <img src={src} />
      </div>
    );
  }
}
```

File for the rest:
```js
import React from 'react';
import ReactDOM from 'react-dom';
import { GuineaPigs } from '../components/GuineaPigs';

const GUINEAPATHS = [
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-1.jpg',
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-2.jpg',
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-3.jpg',
  'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-4.jpg'
];

export class GuineaPigsContainer extends React.Component {
  constructor(props) {
    super(props);

    this.state = { currentGP: 0 };

    this.interval = null;

    this.nextGP = this.nextGP.bind(this);
  }

  nextGP() {
    let current = this.state.currentGP;
    let next = ++current % GUINEAPATHS.length;
    this.setState({ currentGP: next });
  }

  componentDidMount() {
    this.interval = setInterval(this.nextGP, 5000);
  }

  componentWillUnmount() {
    clearInterval(this.interval);
  }

  render() {
  const src = GUINEAPATHS[this.state.currentGP];
  return <GuineaPigs src={src} />;
}
}

ReactDOM.render(
  <GuineaPigsContainer />,
  document.getElementById('app')
);
```