# INTRODUCTION
With php you can evaluate form data sent from a browser, build custom web content to serve the browser, talk to a database, and even send and receive cookies etc.

Why not using JavaScript? Because JS only runs in the browser and can only get information from the website. PHP is server based so has access to all information on the machine.

```HTML
<!DOCTYPE html>
<html>
	<head>
	</head>
	<body>
        <p>
          <?php
        
          ?>
        </p>   
	</body>
</html>
```

## Include external php file
The only possible way is to include your PHP file above or below HTML tags like
```PHP
<?php include("filename.php");?>
<?php require("filename.php");?>
<?php include_once("filename.php");?>
<?php require_once("filename.php");?>
```
Or with inline frame
```
<iframe src="external.php"></iframe>
```

Difference include and require
If a file can't be found in a require the rest of the code won't be executed

## Output
```PHP
    <?php
      echo "I'm learning PHP!";
    ?>
```

## + in JS = . in PHP
```PHP
<?php
   echo "Hello," . " " . "world" . "!";
?>
```

## Data types can be used together in php
```PHP
$sum = 20 + "10"

// Outputs 30
```

## Math
```PHP
<?php
  echo 5 * 7;
?>
```
You can also use comparison operators like <, !== etc.

**Note: needs spacing - 8 > 5 not 8>5**

## Operators
Comparison: "<>" is another way of saying "!="
Logical: you can use "and", "or", "xor" (either one or other, bot not both)

## Variables
```PHP
$myName = "Beyonce";
$myAge = 32;
```

### To access a global variable within a function:
```PHP
global $name;
```

### Use one variable (value) to specify another variable's name
```PHP
$a = "hello";
$hello = "Hi";
echo $$a;  // Outputs "Hi" 
```

## Comments
```PHP
<?php
    // I'm a comment.
?>
```

# IF STATEMENTS
```php
<?php
  $name = "Edgar";

  if ($name == "Simon") {
    print "I know you!";
  }
  else {
    print "Who are you?";
  }
?>
```

# SWITCH STATEMENTS
```php
    <?php
    switch (2) {
        case 0:
            echo 'The value is 0';
            break;
        case 1:
            echo 'The value is 1';
            break;
        case 2:
            echo 'The value is 2';
            break;
        default:
            echo "The value isn't 0, 1 or 2";
    }
    ?>
```
Different cases, same output - don't add break:
```php
case 1:
case 2:
case 3:
    echo '$i is somewhere between 1 and 3.';
    break;
```

# ARRAYS
```php
      <?php
        $tens = array(10, 20, 30, 40, 50);
        $tens[2] = 5;
        echo $tens[2];
      ?>
```
Changes and prints 3rd number;

## Remove elements from array or whole array
```php
unset($array[2]);
unset($array);
```

## Associative Arrays (Maps)
More descriptive values - assign values to values
```php
$myAssocArray = array('year' => 2012, 'colour' => 'blue', 'doors' => 5);

echo $myArray[1];
echo $myAssocArray['colour'];
```

## Multidimensional Arrays
```php
$deck = array(array('2 of Diamonds', 2),
              array('5 of Diamonds', 5),
              array('7 of Diamonds', 7),
              array('9 of Diamonds', 9),
              );
echo 'You have the ' . $deck[3][0] . '!';
```

# LOOPS
```php
<?php
for ($i = 0; $i < 10; $i++) {
    echo $i;
}
// echoes 0123456789
?>
```

```php
$food = array('pizza', 'salad', 'burger');
$length = count($food);
for ($i = 0; $i < $length; $i++) {
        echo $food[$i] . '<br />';
      }
```

## ForEach loops
Goes through every element of a list
```php
<?php
  $numbers = array(1, 2, 3);

  foreach($numbers as $item) {
      echo $item;
  }
?>
```
For each thing in $numbers, assign that thing temporarily to the variable $item.

## For each loops with associative arrays
Access the key
```php
$salad = array('lettuce' => 'with', 'tomato' => 'without', 'onions' => 'with');

foreach ($salad as $ingredient=>$include) {
        echo $include . ' ' . $ingredient . '<br />';
      }
```

## Break out of loop
For example in if statement, when certain item is found, add:
break;

Break out of nested loops:
break 2;
Breaks out of the current loop and the parent loop.

## Skip an item in a loop
Similar to break, add continue;

## While loops
You don't know how many times you want to repeat the loop - will operate as long as condition is true
```php
while(cond) {
   // looped statements go here
}
```

## Do while loops
Code will be executed at least once - will be checked after
```php
<?php
$i = 0;
do {
    echo $i;
} while ($i > 0);
?>
```

# FUNCTIONS
## String length
```php
$length = strlen("david");
print $length;
```
!NOTE: echo has no return value, print does and can be used in expressions

## Return sub string
```php
$myname = "David";
$partial = substr($myname, 0, 3);
print $partial;
```

## Turn String into upper case or lowercase
```php
$uppercase = strtoupper($myname);
$lowercase = strtolower($uppercase);
```

## Find position of a substring
```php
strpos("emily", "e");   // 0
```

## Math
### Round
```php
$round_decimal = round(M_PI, 4);
print $round_decimal; // prints 3.1416
```

### Random number
```php
print rand(1,10);
```
If you don't add min and max it chooses number between 0 and 32767

## Array functions

### Add element to array
```php
$fav_bands = array();
array_push($fav_bands, "Maroon 5");
```

### Return number of elements in array
```php
print count($fav_bands);
```

### Sort and unsort array
```php
sort($array);
rsort($array);
```

### Print array with seperators
```php
print join(", ", $array);
```

## Function
```php
// Here we define the function...
function helloWorld() {
    return "Hello world!";
}
          
// ...and here we call it!
helloWorld();
```
! return saves the value instead of printing it

### Function with arguments
```php
function aboutMe($name, $age){
            echo "Hello! My name is " . $name . " and I am " . $age . " years old.";
            }
        aboutMe("me", "23");
```
! separate different types of values with "."


# OBJECTS
Functions and arrays are objects too

## Classes
```php
  class Classname {

  }
  $obj1 = new Classname();
```

Add properties to class, create new person, echo isAlive status of a person
```php
class Person{
   public $isAlive = true;
   public $firstname;
   public $lastname;
   public $age;
}
$teacher = new Person();
$student = new Person();
            
echo $teacher->isAlive;
```
! The visibility of a property, a method or a constant can be defined by prefixing the declaration with the keywords public, protected or private. Class members declared public can be accessed everywhere. Members declared protected can be accessed only within the class itself and by inheriting classes. Members declared as private may only be accessed by the class that defines the member.

## Constructors
As all persons would be the same - it's a function within a class
You can assign keywords to asign values to new instance (here Person)

```php
public function __construct($firstname, $lastname, $age){
   $this->firstname = $firstname;
   $this->lastname = $lastname;
   $this->age = $age;
}
```
You can then retrieve values like this
```php
$student = new Person("me", "meee", 25);
echo $student->age;
```

### Methods without keywords (__construct)
```php
public function greet(){
  return "Hello, my name is " . $this->firstname . " " . $this->lastname . ". Nice to meet you! :-)";
}

echo $teacher->greet();
```

## Built-in PHP functions

### is_a()
Check if object is instance of a class
```php
if (is_a($me, "Person")) {
          echo "I'm a person, ";
        }
```

## property_exists()
Check if object has a property
```php
if (property_exists($me, "name")) {
          echo "I have a name, ";
        }
```

## method_exists()
Check if object has a method
```php
if (method_exists($me, "dance")) {
          echo "and I know how to dance!";
        }
```

# INHERITANCE
A way for one class to take on the properties or methods of another class. You could say that the one class extends the other.

```php
class Shape {
   public $hasSides = true;
}
        
class Square extends Shape {
}
        
$square = new Square();
        
if ( property_exists($square, "hasSides") ) {
    echo "I have sides!";
}
```

## Overwriting parent methods
```php
class Shape {
  $sides = true;
}

class Square extends Shape {
  $sides = 4;
}
``

## Prevent methods to be overwritten
```php
class Vehicle {
  final public function drive() {
    return "I'm drivin' here!";
  }
}
```

# CONSTANTS
Variables that are not changeable
```php
class Immortal extends Person {
  const alive = true;
}

// If true...
if (Immortal::alive) {
  echo "I live forever!";
}
```
! Use :: to access a constant, constants do not start with $

## Static
The static keyword lets you use a class' property or method without having to create an instance of that class.
```php
class Person {
  public static $isAlive = "Yep!"
  public static function greet() {
    echo "Hello there!";
  }
}

echo Person::$isAlive;
// prints "Yep!"
Person::greet();
// prints "Hello there!"
```

## Final example
```php
class Person {
          public static function say() {
              echo "Here are my thoughts!";
              }
}
class Blogger extends Person {
            const cats = 50;
}
Blogger::say();
echo Blogger::cats;
```

# Pre defined php functions

## func_get_args()
Turns the arguments passed into a function into an array

## is_numeric()
Check if it's a number

## array_sum()

## use ()
Bring variable inside a function
```
function () use($useme) {}
```

## isset()