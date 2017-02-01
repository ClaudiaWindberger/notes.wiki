AngularJS is a JavaScript framework for data driven coding - especially dynamic web apps and single page web apps
Makes it easy to build apps

#BASICS
##Include Angular
```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
```

##Modules
A module contains the different components of an AngularJS app
```js
var app = angular.module("myApp", []);
```

##Directives
We use the ng-app directive to define the application scope.
```js
<body ng-app="myApp">
```
This tells AngularJS that the myApp module will live within the <body> element

##Controller
A controller manages the app's data. 
```js
app.controller('MainController', ['$scope', function($scope) { 
  $scope.title = 'Bla bla'; 
  $scope.promo = 'More bla bla'; 
  $scope.product = {
  	name: 'The Book of Trees', 
  	price: 19 
  }
}]);
```
Here we use the property title to store a string, and attach it to $scope.

Like ng-app, ng-controller is a directive that defines the controller scope. This means that properties attached to $scope in MainController become available to use within the div.
```js
<div class="main" ng-controller="MainController">
```

Advantage with repeat: whenever you add more elements in the controller it automatically adds it on the website

#ARRAYS (in controllers)
The property of a controller can also contain arrays
```js
  $scope.product = [ 
  { 
    name: 'The Book of Trees', 
    price: 19, 
    pubdate: new Date('2014', '03', '08'), 
    cover: 'img/the-book-of-trees.jpg' 
  }, 
  { 
    name: 'Program or be Programmed', 
    price: 8, 
    pubdate: new Date('2013', '08', '01'), 
    cover: 'img/program-or-be-programmed.jpg' 
  } 
]
```
Use the whole array in div
```html
<div ng-repeat="product in products" class="col-md-6"> 
```


#EXPRESSIONS
Are used to display values on the page that we defined in the controller before.
```js
<h1>{{ title }}</h1>
```

##Format the value of an expression
Format a number - to display currency
```html
{{ product.price | currency }}
```
Display a date
```
{{ product.pubdate | date }}
```
Display uppercase
```html
{{ product.name | uppercase }}
```

##Use the image of a controller
Especially handy if you repeat elements of an array
```html
<img ng-src="{{ product.cover }}">
```

#INTERACTIVE (ng-click)
##ng-click
We added the property likes to $scope.products and set it to 0. Now we want to increase the number each time the user clicks on it.
```js
$scope.plusOne = function(index) { 
  $scope.products[index].likes += 1; 
}; 
```
```html
<p class="likes" ng-click="plusOne($index)">{{product.likes}}</p>
```
The ng-click is a directive. When <p> is clicked, it tells to run the plusOne() function in the controller.

Advantage: The function in the controller updates the state of the data. The view automatically changes and displays the updated data. The page doesn't need to reload at any point.

#DIRECTIVES
Example: we have a controller like this
```js
app.controller('MainController', ['$scope', function($scope) {
  $scope.move = {
    icon: 'img/move.jpg',
    title: 'MOVE',
    developer: 'MOVE, Inc.',
    price: 0.99
  };

  $scope.shutterbugg = {
    icon: 'img/shutterbugg.jpg',
    title: 'Shutterbugg',
    developer: 'Chico Dusty',
    price: 2.99
  };
}]);
```
We want to display all information of each product. So far we've inserted each of them separately.
To avoid this we're using a seperate js file with a directive and teach the browser a new HTML element <app-info>, and use it in the view to display each app's details with just one line of code.

To do so we create a new directive named appInfo in a file called appInfo.js
```js
app.directive('appInfo', function() { 
  return { 
    restrict: 'E', 
    scope: { 
      info: '=' 
    }, 
    templateUrl: 'js/directives/appInfo.html' 
  }; 
});
```
The 'E' means it will be used as a new HTML element.

scope specifies that we will pass information into this directive through an attribute named info. The = tells the directive to look for an attribute named info in the <app-info> element.

The data in info becomes available to use in the template given by templateURL.

In the new html we define all information like we would do with each seperate in the index file (but instead of products we use info)
```html
<img class="icon" ng-src="{{ info.icon }}"> 
<h2 class="title">{{ info.title }}</h2> 
<p class="developer">{{ info.developer }}</p> 
<p class="price">{{ info.price | currency }}</p>
```

Then in index.html we use the new directive as the HTML element <app-info>. The objects from the controller's scope ($scope.shutterbugg) pass to the <app-info> element's info attribute so that it displays in the main html for each product. This keeps the main html short and clean. Also, as soon as you update the controller all new info will display automatically.
```html
 <app-info info="shutterbugg"></app-info>
```

##Directive and repeat
To make it even shorter and avoid copy pasting the html above, use repeat to loop through all products
```html
<div class="card" ng-repeat="app in apps">
   <app-info info="app"></app-info>
</div>
```
Now we display all products and all information about them with just one line.

##Interactive directives
When creating a new directive add a fourth option called link
```js
app.directive('installApp', function() { 
  return { 
    restrict: 'E', 
    scope: { 

    }, 
    templateUrl: 'js/directives/installApp.html',
    link: function(scope, element, attrs) { 
      scope.buttonText = "Install", 
      scope.installed = false, 

      scope.download = function() { 
        element.toggleClass('btn-active'); 
        if(scope.installed) { 
          scope.buttonText = "Install"; 
          scope.installed = false; 
        } else { 
          scope.buttonText = "Uninstall"; 
          scope.installed = true; 
        } 
      } 
    }
  }; 
});
```
There are 3 inputs
scope refers to the directive's scope. Any new properties attached to $scope will become available to use in the directive's template.
element refers to the directive's HTML element.
attrs contains the element's attributes.

In installApp.html we add:
```html
<button class="btn btn-active" ng-click="download()"> 
  {{ buttonText }} 
</button>
```
When the button is clicked, ng-click will tell AngularJS to run the download() function in the directive.

The download() function uses the scope.installed property to check if an app is installed.

Finally include it in index:
```html
<install-app></install-app>
```

Unlike jQuery which adds interactivity as a layer on top of HTML, AngularJS treats interactivity as a native component of HTML.

#SERVICES
If data is too much to enter manually or is constantly changing, entering it into the controller isn't enough anymore.
We can read live data from a server instead.

This external JSON object for example contains the weather forcast for the next 3 days
https://s3.amazonaws.com/codecademy-content/courses/ltp4/forecast-api/forecast.json

To access it (keep services in seperate js sheet):
Create a new services called forecast. To get the URL we use $http - it is now available to use inside "forecast".
```js
app.factory('forecast', ['$http', function($http) { 
  return $http.get('https://s3.amazonaws.com/codecademy-content/courses/ltp4/forecast-api/forecast.json') 
            .success(function(data) { 
              return data; 
            }) 
            .error(function(err) { 
              return err; 
            }); 
}]);
```
In the controller we can now use the forecast service. First we add it so it's available to use. Inside the function we get the data from the server and store it in $scope.fiveDay.
```js
app.controller('MainController', ['$scope', 'forecast', function($scope, forecast) { 
  forecast.success(function(data) {
    $scope.fiveDay = data;
  });
}]);
```
In the index.html it can now be used as always
```html
<div class="forecast" ng-repeat="day in fiveDay.days">
  <div class="day row">
    <div class="weekday">
      <p>{{ day.datetime | date }}</p>
    </div>
    <div class="weather">
      <img ng-src="{{ day.icon }}">
    </div>
    <div class="high">
      <p>{{ day.high }}&deg;</p>
    </div>
    <div class="low">
      <p>{{ day.low }}&deg;</p>
   </div>
 </div>
</div>
```
It will now display the weather for all 3 days.

#DIRECTIVE - SERVICES
Directives are a way to make standalone UI components, like <app-info>
Services are a way to make standalone communication logic, like forecast which fetches weather data from a server

#MULTI PAGE APP
In a general js file we use angulars $routeProvider to define the route.
We use .when() to map the URL / to to the controller HomeController and the template home.html
```js
app.config(function ($routeProvider) { 
  $routeProvider 
    .when('/', { 
      controller: 'HomeController', 
      templateUrl: 'views/home.html' 
    }) 
    .otherwise({ 
      redirectTo: '/' 
    }); 
});
```
In photos.js we fetch the photos from the external json and can then use it in the controller.
```js
app.factory('photos', ['$http', function($http) {
  return $http.get('https://s3.amazonaws.com/codecademy-content/courses/ltp4/photos-api/photos.json')
         .success(function(data) {
           return data;
         })
         .error(function(data) {
           return data;
         });
}]);
```

In HomeController we access and store the photos - like with data in previous example.
```js
app.controller('HomeController', ['$scope', 'photos', function($scope, photos) {
  photos.success(function(data) {
    $scope.photos = data;
  });
}]);
```

We can now display it in home.html
```html
<div class="item col-md-4" ng-repeat="photo in photos">
      <a href="#/photos/{{$index}}">
          <img class="img-responsive" ng-src="{{ photo.url }}">
          <p class="author">by {{ photo.author }}</p>
      </a>
 </div>
```

In index.html we can insert home.html:
```html
    <div ng-view></div>
```
Now when a user visits /, a view will be constructed by injecting home.html into the <div ng-view></div> in index.html.