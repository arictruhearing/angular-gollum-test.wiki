# * = points to talk about

# TruHearing Angular Style Guide
### Framework(s)
   - [Gulp](http://yeoman.io/) - Primary build tool
   - [Angular 1.x](https://angularjs.org/) - An Angular state machine
   - [Angular UI Router](https://github.com/angular-ui/ui-router) - An Angular state machine
   - *[Bootstrap](http://getbootstrap.com/) - Our primary CSS framework for layout
   - [SASS](http://sass-lang.com/) - Our CSS preprocessor

### Structure, Naming, Commenting, and Routing

##### Typical App Structure
```ssh
| - app
  | - images
  | - scripts
    | - constants (Angular constants)  
    | - controllers (Angular controllers)
    | - directives (Angular directives)
    | - filters (Angular filters)
    | - resources (Angular resources/models)
    | - services (Angular services)
    | - app.js (Angular entry point, routes, etc)
  | - styles
  | - views (HTML templates consumed by Angular)
  | - index.html (Angular outer wrapper and dependencies managed through Bower)
| - spec
  | - acceptance (Capybara tests)
  | - unit (Karma/Jasmine tests)
```

_*_*_*_*_*_*_
OR
_*_*_*_*_*_*_

```ssh
| - app
  | - module-name
    | - images
    | - controllers
    | - services
    | - styles
  | - another-module-name
    | - images
    | - controllers
    | - directives
    | - views
  | - app.js (Angular entry point, module mashup, routes, etc)
  | - index.html (Angular outer wrapper and dependencies managed through Bower)
| - spec
  | - acceptance (Capybara tests)
  | - unit (Karma/Jasmine tests)
```

##### Default Naming
In-code naming should follow standard JS rules. Files should be descriptive and are not required to be followed with the type of file they represent (i.e. phones_controller.js). This should be assumed by the folder structure.

##### Commenting
We'll be using ngDoc to generate documentation for our various Angular pieces. Comments are required and should be filled out with as much detail as possible. Each section will outline how a comment should look to accomodate the doc generator.

##### Routing (States)
States are managed through the [Angular UI Router API](http://angular-ui.github.io/ui-router/site/#/api/ui.router) and are fairly straight forward.
```js
$stateProvider
  .state('contacts', {
    url: '/contacts',
    templateUrl: 'views/contacts.html',
    controller: 'ContactsCtrl'
  }) // #/contacts - Loads within primary template
  .state('contacts.show', {
    url: '/:id',
    templateUrl: 'views/contacts/show.html', // Template URL
    controller: 'ContactsShowCtrl'
  }) // #/contacts/1 - Loads within 'views/contacts.html' and has access to ContactsCtrl as parent
  .state('payments', {
    url: '/payments',
    templateUrl: 'views/payments.html', // Template URL
    controller: 'PaymentsCtrl'
  });
  //...
```

### Constants

##### Default Naming
Constants should be named in all CAPS and have words seperated by underscores. For example: ``App_Constants`` is not valid where ``APP_CONSTANTS`` is.

##### Constant Nesting
There shouldn't be a need to nest constants.

##### Constant Example
Here's how a constant should be constructed within our applicaitons. The auto generator for this can be used by calling ``yo angular:constant CONSTANT_NAME``, however it considers a constant as a service and throws it in the services directory. You'll need to manually move it ot the constants directory.
```js
'use strict';

/**
 * @ngdoc constant
 * @name ourAngularApp.APP_CONSTANTS
 * @description
 * # APP_CONSTANTS
 * Constant in the ourAngularApp.
 */
angular.module('ourAngularApp')
  .constant('APP_CONSTANTS', {
        someKey: 'someValue'
    });
```

### Controllers

##### Controller Naming
Following standard naming for Angular controllers we'll use the plural form of our model with the suffix "Ctrl". Thus if I have a "Phone" model my master controller for phones would be "PhonesCtrl".

##### Controller Nesting
Controller nesting will be based off models for the application. For example, if I have a "Phone" model I will create a folder for phones in my controllers folder to nest the different controllers that run my models views.
```ssh
| - app
  | - scripts
    | - controllers (Angular controllers)
      | - phones.js (PhonesCtrl master controller / common logic)
      | - phones (Specific view logic)
        | view.js (PhonesViewCtrl)
        | edit.js (PhonesEditCtrl)
        | new.js (PhonesNewCtrl)
```

##### Controller Example
Here's how a controller should be constructed within our applications. This can easily be generated, along with a test, by calling ``yo angular:controller ControllerName``.
```js
'use strict';

/**
 * @ngdoc function
 * @name ourAngularApp.controller:TestCtrl
 * @description
 * # TestCtrl
 * Controller of the ourAngularApp
 */
angular.module('ourAngularApp')
  .controller('TestCtrl', function ($scope) {
    $scope.awesomeThings = [
      'HTML5 Boilerplate',
      'AngularJS',
      'Karma'
    ];
  });
```

##### Controller ``$scope`` vs ``this``
Use ``$scope`` over ``this``. While both ways to pass information work, ``$scope`` is cleaner to test and utilizing the ``$scope`` visibly indicates what gets passed to a particular view vs not.
```js
'use strict';

/**
 * @ngdoc function
 * @name ourAngularApp.controller:TestCtrl
 * @description
 * # TestCtrl
 * Controller of the ourAngularApp
 */
angular.module('ourAngularApp')
  .controller('TestCtrl', function ($scope) {
    // Do
    $scope.myAwesomeFunction = function(model) {
        // Do stuff
    };

    /* VS */

    // Don't do - Requires Controller as Alias
    this.myAwesomeFunction = function(model) {
        // Do stuff
    };
  });
```

### Directives

##### Directive Naming
Directives need to be descriptive if they're not pertaining to a particular element or attribute for a specific model. For example if I want a directive element for building a generic list it should be placed within the root directive folder and called generic-list.js. If directives pertain to a specific model they should be placed within a folder with that models name and named accordingly (i.e. phone-list.js).

##### Service Nesting
Building on what was said above directives can be nested and should be informative based on what they're doing. Directives pertaining to models need to be nested in their own folder.

##### Directive Example
Here's how a directive should be constructed within our applications. This can easily be generated, along with a test, by calling ``yo angular:directive DirectiveName``.
```js
'use strict';

/**
 * @ngdoc directive
 * @name ourAngularApp.directive:GenericList
 * @description
 * # GenericList
 */
angular.module('ourAngularApp')
  .directive('GenericList', function () {
    return {
      template: '<div></div>',
      restrict: 'E',
      link: function postLink(scope, element, attrs) {
        element.text('this is the GenericList directive');
      }
    };
  });
```

### Filters

##### Filter Naming
Filters should be named simliar to how the filter is going to be called from the view.

##### Filter Nesting
Simliar to directives generic filters should not be nested. If you have a specific filter pertaining to a model please put it within an appropriatly named folder for the model you're working with.

##### Filter Example
Filters should be simple by default. Make sure to check one doesn't exist for what you're trying to do before rolling your own. Filters can be generated with:  ``yo angular:filter FilterName``.
```js
'use strict';

/**
 * @ngdoc filter
 * @name ourAngularApp.filter:GenericFilter
 * @function
 * @description
 * # GenericFilter
 * Filter in the ourAngularApp.
 */
angular.module('ourAngularApp')
  .filter('GenericFilter', function () {
    return function (input) {
      return 'GenericFilter filter: ' + input;
    };
  });
```

### Resources (Models)

##### Resource Naming
Let's stick with the standard rails convention for naming our resources/models. The model should pertain to the object we're referring to in singular form.

##### Resource Nesting
Let's keep models to the model root directory.

##### Required Reading
Persistance in any JS framework requires some reading on how it works within that framework. Read through the ngResource documentation [here](https://docs.angularjs.org/api/ngResource/service/$resource).

##### Resource Example
Here's how a resource should be constructed within our applications. As you can see a resource is technically a factory within our application. There is currently no generator for ngResource.
```js
'use strict';

/**
 * @ngdoc resource
 * @name ourAngularApp.PhoneRsrc
 * @description
 * # PhoneRsrc
 * Resource in the ourAngularApp.
 */
angular.module('ourAngularApp')
  .factory('PhoneRsrc', ['$resource', function($resource) {
        return $resource();
    }]);
```

### Services

##### Service Naming
Services should be as or more descriptive as controllers. Services pertaining to model persistance should follow the same name as the model with the suffix "Svc". Services for other situations should be named such that a developer can guess what the service is doing.

##### Service Nesting
Service nesting is allowed when needed. For example if I have a few services pertaining to authentication creating an authentication folder within the services folder is acceptable.

##### Service Example
Here's how a service should be constructed within our applications. This can easily be generated, along with a test, by calling ``yo angular:service ServiceName``.
```js
'use strict';

/**
 * @ngdoc service
 * @name ourAngularApp.TestSvc
 * @description
 * # TestSvc
 * Service in the ourAngularApp.
 */
angular.module('ourAngularApp')
  .service('TestSvc', function () {
    // AngularJS will instantiate a singleton by calling "new" on this function
  });
```

### Testing

##### Rundown
Testing will be done using the built in Jasmine/Karma testing suite. Each piece of our angular app can be individually unit tested and we can run a separate instance for doing automation and E2E testing. Each piece of our angular application has a folder within "test/spec" and when using the yeoman generators you should see a spec file for your piece. To run your tests just type ``grunt test`` or ``grunt test --server`` to keep it running in the background.

##### Required Reading
Head on over to [Jasmine's](http://jasmine.github.io/2.2/introduction.html) website and read up on what you can do. For mocking server calls and other data look into [ngMock](https://docs.angularjs.org/api/ngMock/service/$httpBackend).
