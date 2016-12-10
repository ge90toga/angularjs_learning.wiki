### Don't add ng-controller when you are using template
Here is a problem I had in my angular learning single-page application:

I got a app.js like this:
```javascript
var myApp = angular.module('myApp', ['ngRoute']);

myApp.config(function ($routeProvider) {
    $routeProvider
        .when('/', {
            templateUrl: 'pages/main.html',
            controller: 'mainController'
        })

        .when('/second', {
            templateUrl: 'pages/second.html',
            controller: 'secondController'
        })

        .when('/second/:num', {
            templateUrl: 'pages/second.html',
            controller: 'secondController'
        })
});



myApp.controller('mainController', ['$scope', '$log', 'nameService', function($scope, $log, nameService) {
    $log.info($scope);
}]);

```

In my index.html, I wrote
```html
<div class="container" ng-controller="mainController">
  <div ng-view></div>
</div>

</body>
</html>
```

I always had two log output outputs $scope, with different ids. Because I wrote ng-controller directive when I don't need to therefore I had two mainController with two scopes!

