# Basics
Link to a js file and include jquery before closing body tag
```html
<script src='https://code.jquery.com/jquery-3.1.0.min.js'></script>
<script src='js/main.js'></script>
```

```js
var myString = "undefined";
var myNumber = 5;
var myBoolean = true;


## Print
```js
console.log("Name: " + myString);
```
If instead of print you just want to save result use "return"
!NOTE When a return statement is reached, the execution of the current function stops and control returns to the calling location.

## Create pop up
```js
alert('Hello JavaScript!');
```

## Select a class from HTML
```js
var header = document.getElementsByClassName('example-class-name');
```

## Random
Random number between 0 and 1
```js
Math.random();
```
!NOTE: Needs to be capital letter!!

Random number between 0 and 50
```js
Math.random() * 50;
```

Random number between min and max
```js
Math.random() * (max - min + 1)) + min
```

## Round down
```js
Math.floor();
```

## Check if number is even
```js
function isEven(value){
    if (value%2 == 0)
        return true;
    else
        return false;
}
```

## Comments
// Small comment
/* Long comment */

## If true
```js
var needCoffee = true;
if (needCoffee) {
    console.log('Finding coffee');
} else {
    console.log('Keep on keeping on!');
}
```

## Comparisons
"==="
"!=="

```js
  if (val == 12) { // Change this line
    return "Equal";
  }
```
Will return true if the val is 12 and "12"
```js
  if (val === 12) { // Change this line
    return "Equal";
  }
```
will only return true if val is 12

Same with != and !==

Careful with && operators!
This will return an arrow
```js
if (val <= 50 && >= 25) {
   return "Yes";
 }
```
This is right
```js
if (val <= 50 && val >= 25) {
   return "Yes";
}
```

## Check if value is a number
```js
isNaN(val)
```

## Check if value is a boolean
```js
if(typeof(variable) === "boolean"){
  // variable is a boolean
}
```

## Assigning values
!NOTE: var a = b;
If b changes at some point also a changes
To avoid this:
```js
var copyOfMyArray = myArray.slice(0);
```

# Strings
## Turn string into number
```js
parseInt('10');
parseFloat('2.50');
```

## Quotes in a string:
```js
var sampleStr = "Alan said, \"Peter is learning JavaScript\".";
```
String values are immutable, which means that they cannot be altered once created. You need to assign a new value:
```js
var myStr = "Bob";
myStr = "Job";
``` 
!NOTE: Unlike strings, the entries of arrays are mutable and can be changed freely.

## Look for strings or string patterns (expressions)
We want to find the word "the" in the string "The dog chased the cat", we could use the following regular expression: 

```js
var testString ="The dog chased the cat";
var expression = /the/gi;
```
And count the matches of expression in testString
```js
var theCount = testString.match(expression).length;
```

/ is the end of the regular expression.
g means global, which causes the pattern to return all matches in the string, not just the first one.
i means that we want to ignore the case (uppercase or lowercase)

## Find numbers with regular expressions
With the digit selector "/d" we can find one digit in a string
Appending a plus sign (+) after the selector, allows this regular expression to match one or more digits.

```js
var expression = /\d+/g;
```

## Find white space in a string
We can also use regular expression selectors like \s to find whitespace in a string.

The whitespace characters are " " (space), \r (the carriage return), \n (newline), \t (tab), and \f (the form feed).

```js
var expression = /\s+/g;  
```

## Invert a regular expression
You can invert any match by using the uppercase version of the regular expression selector.
For example, \s will match any whitespace, and \S will match anything that isn't whitespace.

```js
var expression = /\S/g;
```
Finds non-space characters

## Substring and substr
substr (MDN) takes parameters as (from, length).
substring (MDN) takes parameters as (from, to).
```js
console.log("abc".substr(1,2)); // returns "bc"
console.log("abc".substring(1,2)); // returns "b"
```

```js
var anyString = 'Mozilla';
var anyString4 = anyString.substring(anyString.length - 4); // Displays 'illa' the last 4 characters
```

## Slice a string
```js
var str1 = 'The morning is upon us.', // the length of str1 is 23.
    str2 = str1.slice(1, 8), // OUTPUT: he morn
    str3 = str1.slice(4, -2), // OUTPUT: morning is upon u
    str4 = str1.slice(12), // OUTPUT: is upon us.
```
str.slice(4, -2) extracts the fifth character through the third to last character in the string.

# Switch statement
For more readability with long else ifs

```js
var groceryItem = 'papaya';

switch (groceryItem) {
  case 'tomato':
    console.log('Tomatoes are $0.49');
    break;
  case 'lime':
    console.log('Limes are $1.49');
    break;
  case 'papaya':
    console.log('Papayas are $1.29');
    break;
  default:
    console.log('Invalid item');
    break;
}
```

If you want the same result for more cases:
```js
switch(val) {
  case 1:
  case 2:
  case 3:
    console.log("1, 2, or 3");
    break;
  case 4:
    console.log("4 alone");
}
```

## Indexof (check how many chars of one string match another)
```js
'Blue Whale'.indexOf('Blue');     // returns  0
'Blue Whale'.indexOf('Blute');    // returns -1
```
! It is case sensitive

Add a starting point (it will still return the original position - not from the starting point)
```js
'Blue Whale'.indexOf('Whale', 0); // returns  5
'Blue Whale'.indexOf('Whale', 5); // returns  5
```

Return the position of the last found match
```js
var anyString = 'Brave new world';

console.log(anyString.indexOf('w'));
// logs 8
console.log(anyString.lastIndexOf('w'));
// logs 10
```

# Functions
```js
var calculatorOn = false;

function pressPowerButton() {
  if (calculatorOn) {
    console.log('Calculator turning off.');
    calculatorOn = false;
  } else {
    console.log('Calculator turning on.');
    calculatorOn = true;
  }
}

pressPowerButton();
// Output: Calculator turning on.

pressPowerButton();
// Output: Calculator turning off.
```

# Arrays
```js
var bucketList = ['Rappel into a cave', 'Take a falconry class', 'Learn to juggle'];
```

## Print a character of a string - same as array
```js
var hello = 'Hello World';
console.log(hello[6]);
// Output: W
```

## Get length of array
```js
console.log(bucketList.length);
```

## Push new items to end of array
```js
var bucketList = ['item 0', 'item 1', 'item 2'];

bucketList.push('item 3', 'item 4');
```

## Push new items to beginning of array
```js
ourArray.unshift("Happy"); 
```

## Delete last item from array
```js
var bucketList = ['item 0', 'item 1', 'item 2'];

bucketList.pop();
```

## Delete first item from array
```js
bucketList.shift();
```

## Slice arrays
```js
var fruits = ['Banana', 'Orange', 'Lemon', 'Apple', 'Mango'];
var citrus = fruits.slice(1, 3); // ['Orange','Lemon']
```

## Splice (add or remove element in certain position)
```js
array.splice(start)
array.splice(start, deleteCount)
array.splice(start, deleteCount, item1, item2, ...)
```

Add drum after second element
```js
var myFish = ['angel', 'clown', 'mandarin', 'sturgeon'];
myFish.splice(2, 0, 'drum');  // ["angel", "clown", "drum", "mandarin", "sturgeon"]
```

And remove it again
```js
myFish.splice(2, 1); 
```

## Maps (Go through every value in an array within function)
The function will perform the return for every value in the array
```js
var oldArray = [1, 2, 3];
var timesFour = oldArray.map(function(val){
  return val * 4;
});
console.log(timesFour); // returns [4, 8, 12]
```

## Filter
The filter method is used to iterate through an array and filter out elements where a given condition is not true.

In the new array only keep elements that are not 5:
```js
array = array.filter(function(val) {
  return val !== 5;
});
```

## Only keep non falsy characters
falsy = Booleans (false, null, 0, "", undefined, and NaN)
```js
 var myArray = arr.filter(function(val){ 
    return Boolean(val) !== false; 
  });
```

## Only keep A-Z and numbers in a string
```js
 var Result = string.replace(/[^A-Za-z0-9]/g, '');
```

## Remove Duplicates
```js
    var unique = myArray.filter(function(elem, index, self) {
    return index == self.indexOf(elem);
});
```

## Turn first character of string to uppercase:
```js
str = str.replace(/(^|\s)[a-z]/g,function(f){return f.toUpperCase();});
```

## Sort
Sort from small to large
```js
var array = [1, 12, 21, 2];
array.sort(function(a, b) {
  return a - b;
});
```

## Reverse
```js
var myArray = [1, 2, 3];
myArray.reverse();
```

## Merge arrays
```js
newArray = oldArray.concat(otherArray);
```

## Split string into array
Split after every "s"
```js
var array = string.split('s');
```

## Join arrays to string
```js
var veggies = ["Celery", "Radish", "Carrot", "Potato"];
var salad = veggies.join(" and ");
console.log(salad); // "Celery and Radish and Carrot and Potato" 
```

## Check if all elements in array match a certain condition
Check if all the values in the ages array are 18 or over:
```js
var ages = [32, 33, 16, 40];

function checkAdult(age) {
    return age >= 18;
}

function myFunction() {
    document.getElementById("demo").innerHTML = ages.every(checkAdult);
}
```
Will return false

## Run function on each element of array
```js
var a = ['a', 'b', 'c'];

a.forEach(function(element) {
    console.log(element);
});
```


# Loops
## For loops
Loop through all values of an array

```js
var animals = ["Grizzly Bear", "Sloth", "Sea Lion"];

for (var i = 0; i < animals.length; i++) {
  console.log(animals[i]);
}

// Output:
// Grizzly Bear
// Sloth
// Sea Lion
```

## Compare two arrays for a matching value
```js
var myPlaces = ['Paris', 'New York', 'Barcelona'];
var friendPlaces = ['Rome', 'Chicago', 'Paris'];

for (var i = 0; i < myPlaces.length; i++) {
  
  for (var j = 0; j < friendPlaces.length; j++) {
    	if(myPlaces[i] === friendPlaces[j]){
         console.log(myPlaces[i]);
         }
  }
}
```
## While loop
Loop until condition is true - then stop
Example: Draw a random card until you got spade
```js
var cards = ['Diamond', 'Spade', 'Heart', 'Club'];
var currentCard = "Heart";

while(currentCard !== "Spade"){
      console.log(currentCard);
  		var randomNumber = Math.floor(Math.random() * 3);
  		currentCard = cards[randomNumber];
      }
```

## Looping through nested properties
```js
var arr = [
  [1,2], [3,4], [5,6]
];
for (var i=0; i < arr.length; i++) {
  for (var j=0; j < arr[i].length; j++) {
    console.log(arr[i][j]);
  }
}
```

# OBJECTS
Objects are similar to arrays, except that instead of using indexes to access and modify their data, you access the data in objects through what are called properties.
```js
var cat = {
  "name": "Whiskers",
  "legs": 4,
  "tails": 1,
  "enemies": ["Water", "Dogs"]
};
```
## Accessing objects
```js
var myObj = {
  prop1: "val1",
  prop2: "val2"
};
var prop1val = myObj.prop1; // val1
var prop2val = myObj.prop2; // val2
```
The second way to access the properties of an object is bracket notation ([]). If the property of the object you are trying to access has a space in it, you will need to use bracket notation.
```js
var myObj = {
  "Space Name": "Kirk",
  "More Space": "Spock"
};
myObj["Space Name"]; // Kirk
myObj['More Space']; // Spock
```
Like this you can also use a variable as value:
```js
var myDog = "Hunter";
var dogs = {
  Fido: "Mutt",
  Hunter: "Doberman",
  Snoopie: "Beagle"
}
var breed = dogs[myDog];
console.log(breed);// "Doberman"
```

## Changing object properties / add a new property
```js
var myDog = {
  "name": "Coder",
  "legs": 4,
};
myDog["name"] = "Happy Coder";
```
In the same way you can add a new property

## Delete a property
```js
delete myDog["tails"];
```

## Check if property exists
```js
var myObj = {
  top: "hat",
  bottom: "pants"
};
myObj.hasOwnProperty("top");    // true
myObj.hasOwnProperty("middle"); // false
```

## JSON (nested objects)
A data interchange format used to store data.
Additional objects need to be seperated by comma.
```js
var myMusic = [
  {
    "artist": "Billy Joel",
    "title": "Piano Man",
    "release_year": 1973,
    "formats": [ 
      "CS", 
      "8T", 
      "LP" ],
    "gold": true
  },
    {
    "artist": "Billy Joel",
    "title": "Piano Man",
    "release_year": 1973,
    "formats": [ 
      "CS", 
      "8T", 
      "LP" ],
    "gold": true
  }
];
```

### Accessing nested properties
```js
var ourStorage = {
  "desk": {
    "drawer": "stapler"
  },
  "cabinet": {
    "top drawer": { 
      "folder1": "a file",
      "folder2": "secrets"
    },
    "bottom drawer": "soda"
  }
};
ourStorage.cabinet["top drawer"].folder2;  // "secrets"
```

## Construct objects with function
Instead of
```js
var car = {
  "wheels":4,
  "engines":1,
  "seats":5
};
```
We can declare it like this
```js
var Car = function() {
  this.wheels = 4;
  this.engines = 1;
  this.seats = 5;
};
```
A constructor function is given a capitalized name to make it clear that it is a constructor.

### Add new properties to the constructor
Now we don't need to repeat all properties when creating a new object. We can just call the function:
```js
var myCar = new Car();
```
In the background the object will now look like this:
```js
{
  wheels: 4,
  engines: 1,
  seats: 5
}
```
It can now be treated like any other object. For example we want to add an additional property:
```js
myCar.nickname = "car";
```

### I want to choose the values individually
Just add parameters:
```js
var Car = function(wheels, seats, engines) {
  this.wheels = wheels;
  this.seats = seats;
  this.engines = engines;
};
```
```js
var myCar = new Car(6, 3, 1);
```
This means the variables are also accessible outside the function. If you want it to be private, define a var within the function.
