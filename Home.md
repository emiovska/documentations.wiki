Up to now the documentation detailed how to get started with Karma and Jasmine for AngularJS, the first steps necessary to get setup with the tooling. Now we can focus on taking a more in-depth look into the AngularJS framework, starting with the ngMock module. ngMock was designed to make it easier to unit test modules. It also extends some of the core services to make testing asynchronous code easier.

* Understanding Angular Modules and Mock.Module

To recap, an Angular module acts like a container for different components that make up an angular app. The angular.module is the global place for creating these containers. If we were starting up a conventional angular application in the browser, we would need to initialize the application. There are two ways of doing this: using the ng-app directive or manually bootstrapping the application using angular.bootstrap. 
When we run unit test, we don’t load a browser in the same way. As a solution to this problem is angular.mock.module which provides this mechanism to initialize Angular modules in a unit test. To initialize a module in a unit test you can just add the following line of code:
```javascript
angular.mock.module('MODULE_NAME');
``` 
or
```jacascript
module('MODULE_NAME');
```
The both provided syntax are valid because the ngMock makes module available on the window object, therefore angular.mock.module and module are the same thing. To avoid confusion between angular.module, angular.mock.module and window.module maybe is better to fully qualified the module with angular.mock.module. Here is a link of the [source code](https://github.com/bbraithwaite/angular.js/blob/master/src/ngMock/angular-mocks.js#L2259) of the ngMock module.

 * Understanding Mock.Inject

After we load the module in some unit test usually we have to obtain some service to test some implemented functionality. This is where the angular.mock.inject functionality helps us. Here is an example how to get an existing service from the loaded module 
```javascript
var service;   
// Get the service from the injector
angular.mock.inject(function(SERVICE_NAME) {
   service = SERVICE_NAME;
});
``` 
The mock.module and mock.injector we just saw work together as follows:
 1. We registered module via angular.mock.module.
 2. We called the inject function, passing a function with an argument called SERVICE_NAME.
 3. The injector looks for an object within the loaded module(s) for something called SERVICE_NAME.
 4. It finds the SERVICE_NAME within the loaded module, and passes an instance to our function.
 5. The local variable service is holding a reference to the requested service.
 6. We can use the local variable service as a regular injected service.

* Using ngMock’s $controller service

The controller service is a decorator for $controller with an additional bindings parameter, useful when testing controllers. It acts as decorator to angular’s $controllerProvider.
Before starting to use the $controller service we should inject it as was demonstrated above
```javascript
angular.mock.inject(function (_$controller_) {
   // The injector unwraps the underscores (_) from around the parameter names when matching
   $controller = _$controller_;
}));
```
The use of underscore wrapping is a convention in angular that allows us to use the same name for a variable.
The most common scenario to get an instance of a controller is to get by its name. Here is an example:
```javascript
var $scope = {};
var controller= $controller('CONTROLLER_NAME', { $scope: $scope });
```

Sometimes when the controller has dependencies to some services and we want to mock them, then suitable way to do this is to mock the bindings. Here is an example how we can do this:
```javascript
var $scope = {};
var mockService = function SERVICE_NAME() {
    return [{ name: 'Tea' }, { name: 'Syrup' }];
}
var controller = $controller('CONTROLLER_NAME', { $scope: $scope, SERVICE: SERVICE_NAME});
```

* Unit testing $timeout 

Usually there are service or controllers which use the $timeout service. Testing such as services or controllers is not straight forward because of the asynchronous behavior. As a solution for this is the ngMock’s $timeout service. The service acts as a decorator for AngularJS’ $timeout service for the context of unit tests. The $TimeoutDecorator service in ngMock retains the standard methods available in AngularJS’ implementation, with the addition of two new methods that enable us to test code that uses this service. The key feature in this service, is the flush function. The flush function causes the timeout to terminate immediately, thus giving us synchronous execution and ensuring that when we reach the expect function. Here is an example:
```javascript
var controllerWithTimeout= $controller('CONTROLLER_WITH_TIMEOUT', { $scope: $scope });
$scope.functionWithTimeout();
// flush timeout(s) for all code under test.
$timeout.flush();
// this will throw an exception if there are any pending timeouts.
$timeout.verifyNoPendingTasks();
    
//test expected result as a synchronous function 
```

* Unit Test $http

When writing a unit tests most of the time the the backend services should be mock to perform a valid unit test. For this purpose is ngMock’s $httpBackend.
There multiple scenarios when a front end application interacts with backend services
1. Sending a data object

In this case the data should match data being sent in the code under test. Here is an example
```javascript
it('should post data object', inject(function($http) {
    
    var $scope = {};

    /* Code Under Test */
    $http.post('http://host/auth', { 
        username: 'hardcoded_user',
        password: 'hardcoded_password'
      })
      .success(function(data, status, headers, config) {
        $scope.user = data;
      });
    /* End Code */


    $httpBackend
      .when('POST', 'http://host/auth', { 
        username: 'hardcoded_user',
        password: 'hardcoded_password' 
      })
      .respond({ 
        username: 'hardcoded_user'
      });


    $httpBackend.flush();

    expect($scope.user).toEqual({ username: 'hardcoded_user' });

  }));
```
2. Add header to the request

Here is an example how we can add header when perform some request:
```javascript
it('should use Object', inject(function($http) {
  
  var $scope = {};

  /* code under test */
  $http.get('http://host/endpoint', {
    headers: { 'authToken': 'AUTH_TOKEN' }
  })
  .success(function(data, status, headers, config) {
    $scope.data= data;
  });
  /* end */

  $httpBackend
    .when('GET', 'http://host/endpoint', undefined, {
      authToken: "AUTH_TOKEN", 
      Accept: "application/json, text/plain, */*"
    })
    .respond(200, { data: 'value' });

  $httpBackend.flush();

  expect($scope.data).toEqual({ data: 'value' });

}));
```
3. Using response function

Multiple time there is a necessary to interact with the response object. Here is an example
```javascript
it('should use respond with params', inject(function($http) {
  
  var $scope = {};

  /* code under test */
  $http
    .get('http://host/endpoint')
    .success(function(data, status, headers, config, statusText) {
      // demonstrates how the values set in respond are used
      if (status === 200) {
        $scope.data= data;
        $scope.tokenValue = headers('token');
      }
    });
  /* end */

  $httpBackend
    .when('GET', 'http://host/endpoint')
    .respond(200, { data: 'value' }, { token: 'token value' }, 'OK');

  $httpBackend.flush();

  expect($scope.data).toEqual({ data: 'value' });
  expect($scope.tokenValue).toEqual('token value');

}));
```

