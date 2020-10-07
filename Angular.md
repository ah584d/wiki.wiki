# AngularJS

### Binding
ng-bind has one-way data binding ($scope --> view). It has a shortcut {{ val }} which displays the scope value $scope.val inserted into html where val is a variable name.

ng-model is intended to be put inside of form elements and has two-way data binding ($scope --> view and view --> $scope) e.g. <input ng-model="val"/>.

* tinyurl.com/AngularJSDemos
* builtwith.angularjs.org
* angular-ui.github.io
* mgcrea.github.io/angular-strap
* pluralsight.com

 data-ng-app="  <!-- avraham : this is the way to bind field content to a variable -->"
 data-ng-model="inputField"   {{binding data to var inputField}}
  <li data-ng-repeat="myresult in resultsArray">

view <-- $scope --> controller

<div data-ng-controller="SearchController"> declare the layer between view and controller.
The function SearchController will get $ scope and it will able to communicate
between view and controller

var app = angular.module('myApp', []);   in the [] we get the dependency injection

data-ng-app="" adding it will break the appli

### Form Validation

    $pristine: It will be TRUE, if the user has not interacted with the form yet
    $dirty: It will be TRUE, if the user has already interacted with the form.
    $valid: It will be TRUE, if all containing form and controls are valid
    $invalid: It will be TRUE, if at least one containing form and control is invalid.
    $error: Is an object hash, containing references to all invalid controls or forms, where:
        keys are validation tokens (error names)
        values are arrays of controls or forms that are invalid with given error.


### Directive

    @ Attribute string binding
    = Two-way model binding
    & Callback method binding


    The '@' binding is intended for interpolated strings
    The '=' binding is intended for structured data that should be shared between scopes
    The '&' binding is intended for repeatedly executing an expression that is bound to the parent scope


## Angular X
1. add reference in the components index
2. add reference in the module index
3. @ViewChild('modal') _modal;  will get the html object #modal="bs-modal"
4. call function after view rendered:ngAfterViewChecked
5. entryComponents:

