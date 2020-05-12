# JavaScript

## Function parameter passed by value or reference
It's always pass by value, but for objects the value of the variable is a reference. Because of this, when you pass an object and change its members, those changes persist outside of the function. This makes it look like pass by reference. But if you actually change the value of the object variable you will see that the change does not persist, proving it's really pass by value.
```
Example:

function changeObject(x) {
  x = { member: "bar" };
  console.log("in changeObject: " + x.member);
}

function changeMember(x) {
  x.member = "bar";
  console.log("in changeMember: " + x.member);
}

var x = { member: "foo" };

console.log("before changeObject: " + x.member);
changeObject(x);
console.log("after changeObject: " + x.member); /* change did not persist */

console.log("before changeMember: " + x.member);
changeMember(x);
console.log("after changeMember: " + x.member); /* change persists */
```

## Promises
* https://italonascimento.github.io/applying-a-timeout-to-your-promises/

## Destructuring
```
var robotA = { name: "Bender" };
var robotB = { name: "Flexo" };

var { name: nameA } = robotA;
var { name: nameB } = robotB;

console.log(nameA);
// "Bender"
console.log(nameB);
// "Flexo"
```



## AngularJS

### BINDING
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

### FORM VALIDATION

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

---------------------------------------------------------------------------------------------------------
Angular 2
---------------------------------------------------------------------------------------------------------

1. add reference in the components index
2. add reference in the module index
3. @ViewChild('modal') _modal;  will get the html object #modal="bs-modal"
4. call function after view rendered:ngAfterViewChecked
5. entryComponents:
---------------------------------------------------------------------------------------------------------
Parsing
---------------------------------------------------------------------------------------------------------

lodash loops objects property while native filter/map loops maps

use filter to exclude a member of an arrays: myArray.filter((property:string)=>{ return property.name==='coucou'})
use Object.keys(obj).forEach((property:string)=>{}) to loop key object
use let keys = Array.from( myMap.keys() ); to get array containing a map keys
use _.forEach(obj, (property:ValueType)=>{}) to loop values object
use myArray.map((itemMember:type)=>{return itemMember +1}) to transform existing array
find
reject
---------------------------------------------------------------------------------------------------------
TS
---------------------------------------------------------------------------------------------------------
* pair object definition:
{ [id: string]: number; }


* Map
var arr : { [key:string]:number; } = {};
var arr = new Map<string, any>();

* get function arguments as an array
style('opacity', (...args)=> {
                let index = args[1];
				});

* use TS type from third party in ng1

declare var Expo:any; and then you could use the type Expo

* singleton

class MyClass
{
    private static _instance: MyClass;

    private constructor()
    {
        //...
    }

    public static get Instance()
    {
        // Do you need arguments? Make it a regular method instead.
        return this._instance || (this._instance = new this());
    }
}

const myClassInstance = MyClass.Instance;

export type RequestStatus  = 'loading' | 'idle' | 'error';
---------------------------------------------------------------------------------------------------------
JS
---------------------------------------------------------------------------------------------------------
* Destructuring Aliases

const {value, name, age} = {'value': 'eeret', 'name':'fhghgj', 'age':3434}


* Using Object Destructuring and Property Shorthand

  const object = { a: 5, b: 6, c: 7  };
  const objectWithPickedProps = (({ a, c }) => ({ a, c }))(object);

   console.log(objectWithPickedProps); // { a: 5, c: 7 }

* equivalent syntax

        const subFlowParams = (({ organization, project , env: flowEnvironment }) =>
									({ organization, project, flowEnvironment }))(flowParams);

		const subflowServiceParams = (({ contextPath:flowUri, hostAddress }) =>
									({ flowUri, hostAddress }))(flowServiceParams);

		const iFlowBaseUrl = {...subFlowParams, ...subflowServiceParams,
			namespace: this.defaultNamespace,
			version: DEFAULT_VERSION,
			envType: this.envType,
			properties: null,
			routeOffer: 'DEFAULT',
			grmEnv: this.getGrmEnv(flowParams)
		};
 same as:
		return {
			flowUri: flowServiceParams.contextPath,
			organization: flowParams.organization,
			namespace: this.defaultNamespace,
			project:flowParams.project,
			flowEnvironment: flowParams.env,
			version: DEFAULT_VERSION,
			envType: this.envType,
			properties: null,
			routeOffer: 'DEFAULT',
			hostAddress: flowServiceParams.hostAddress,
			grmEnv: this.getGrmEnv(flowParams)
		};


* destructuring for function parameters

 pass the full object as parameter and split it in the function signature

 function removeBreakpoint({ url, line, column }) {
  // ...
 }
* spread operator

    let copyObject = {
    	a: originalObject.a,
    	b: originalObject.b
    	c: new value
    }
    is equivalent to

    let copyObject = {
    	...originalObject,
    	c: new value
    }

adding a key on condition:

const buildAnObjectFromAQuery = query => ({
  ...query.foo && { foo: query.foo },
  ...query.bar && { bar: query.bar },
});

- https://pawelgrzybek.com/til-the-power-of-json-stringify-replacer-parameter/

-    const dude = {
      name: "Pawel",
      friends: new Set(["Dan", "Pedro", "Mr Gregory"])
    };
    const dudeStringified = JSON.stringify(dude, (key, value) =>
      value instanceof Set ? [...value] : value
    );

    console.log(dudeStringified);
    // {"name":"Pawel","friends":["Dan","Pedro","Mr Gregory"]}
* Get Unique Values of an Array
    var j = [...new Set([1, 2, 3, 3])]
    >> [1, 2, 3]

* Create Empty Objects
    Sure you can create an object that seems empty with {}, but that object still has a __proto__ and the usual hasOwnProperty and other object methods. There is a way, however, to create a pure "dictionary" object:
    let dict = Object.create(null);

    // dict.__proto__ === "undefined"
    // No object properties exist until you add them

* Assign default values to object use Object.assign

    Object.assign(target, source_1, ..., source_n)// it read from right to left

    const shapeConfig = {
    type: "cube",
    width: 200
    // Exclude the 'height' key
    };

    function createShape(config) {
        config = Object.assign(
          {
            type: "cube",
            width: 250,
            height: 250
          },
          config
        );

        ...
    }

    createShape(shapeConfig);


* Convert arrays element types:
    // number to strings
    var strArr = [1,2,3,4,5].map(String);
    // ["1","2","3","4","5"]

https://blog.bitsrc.io/6-tricks-with-resting-and-spreading-javascript-objects-68d585bdc83
* Dynamically Exclude Properties : Create function which receive a model a remove an attribute from this model, and return another function.

    const removeProperty = (prop) => ({ [prop]: _, ...rest }) => rest;
	//                      ----        ------
	//                           \   /
	//                   dynamic destructuring

	const getInvalidPayload = (payload) => {
		const removeOrgId = removeProperty('orgId');//orgId is the field that we want to remove from the model
		return removeOrgId(payload);
	}

* check that property exists in a inner object
 - ${deploymentSpec.metadata.name} will fail if deploymentSpec is undefined
 - ${((deploymentSpec || {} as any).metadata || {} as any).name} will not fail

* or using destructuring:

    var results;
    if(data && data.hits && data.hits.hits && data.hits.hits && data.hits.hits.results) {
        results = data.hits.hits.results;
    } else {
        results = [];
    }
    --->
 const {data: {hits: {hits: results = []} = {}} = {}} = response;

* print all array members specific property in one line:
 - this.logger.info(`Pod(s) status successfully received ${podsStatusPerFlow.map(({ phase }) => phase).join(',')}`);

* convert map/array into object (es2019)
    Object.fromEntries()

    Object.fromEntries method transforms a list of key-value pairs into an object.
    You can transform a map or array of arrays into an object.
    It does the reverse of Object.entries, which converts the given object into its key-value pair representation.

    Imagine that you have a list of users containing the user name and age as individual items.
    You can use Object.fromEntries to transform that list into an object.

    const users = [['John', 49], ['Frank', 25], ['David', 36]];
    const usersAge = Object.fromEntries(users);
    console.log(usersAge);

    // outputs: {John: 49, Frank: 25, David: 36}

 ---------------------------------------------------------------------------------------------------------
 Rx/JS
 ---------------------------------------------------------------------------------------------------------

 * use switMap if the return value is an observable
 * use map when you return an object which is not an observable
 * dont do switchMap(() return of('something')) but use instead map(()=> return 'something')
