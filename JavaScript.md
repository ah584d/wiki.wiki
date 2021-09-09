# General JS
### Function parameter passed by value or reference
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

### Promises
* https://italonascimento.github.io/applying-a-timeout-to-your-promises/

## Destructuring
### General example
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

### Destructuring Aliases
```
const {value, name, age} = {'value': 'eeret', 'name':'fhghgj', 'age':3434}
```

### Using Object destructuring and Property Shorthand, to build new object with partials properties
```
const object = { a: 5, b: 6, c: 7  };
const objectWithPickedProps = (({ a, c }) => ({ a, c }))(object);

console.log(objectWithPickedProps); // { a: 5, c: 7 }

// more generic function:
getPartialObject(keys: string[], sourceObject: any): any {
   return _.pick(sourceObject, keys);
}

getPartialObject(['key1',
		 'key2'
		], sourceObject);
```
### Equivalents syntax's

Following snippet :
```
const subFlowParams = (({ organization, project , env: flowEnvironment }) => ({ organization, project, flowEnvironment }))(flowParams);

const subflowServiceParams = (({ contextPath:flowUri, hostAddress }) => ({ flowUri, hostAddress}))(flowServiceParams);

const iFlowBaseUrl = {...subFlowParams, ...subflowServiceParams,
		namespace: this.defaultNamespace,
		version: DEFAULT_VERSION,
		envType: this.envType,
		properties: null,
		routeOffer: 'DEFAULT',
		grmEnv: this.getGrmEnv(flowParams)
};
```
is the same as:
```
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

```
### Destructuring for function parameters (js not Ts)

pass the full object as parameter and split it in the function signature
```
function removeBreakpoint({ url, line, column }) {
  // ...
}
```
### Deep destructuring
```
let cagingIt = {
      foo: {
        bar: 'Nick Cage'
      }
    };
let { foo: {bar: name} } = cagingIt;

console.log(name); // "Nick Cage"
```
In this example, foo is referring to the property name "foo". Following the colon, we then use bar which refers to the property "bar". Finally, name acts as the variable storing the value.

* Deep destructuring with default value
```
const user ={
   id: 339,
   name: 'fred',
   age: 42,
   education: {
      degree: 'master'
   }
};

const {education: {degree}} = user
console.log(degree); //master
```
* But what happens when the nested object is missing?
```
const user ={
   id: 339,
   name: 'fred',
   age: 42
};

const {education: {degree}} = user // TypeError: Cannot match against 'undefined' or 'null'.
console.log(degree); //master
```
* We can solve it by adding a default value
```
const user ={
   id: 339,
   name: 'fred',
   age: 42
};

const {education: {degree}={}} = user
console.log(degree); //undefined
```
* As for array destructuring, you would handle it like so:
```
let cagingIt = {
      foo: {
        bar: 'Nick Cage',
        counts: [1, 2, 3]
      }
    };

let { foo: {counts: [ ct1, ct2, ct3 ]} } = cagingIt;
console.log(ct2); // prints 2
```
### Spread operator
```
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
```
### Adding a key on condition:
```
const buildAnObjectFromAQuery = query => ({
  ...query.foo && { foo: query.foo },
  ...query.bar && { bar: query.bar },
});

const a = {
   ...(someCondition && {b: 5})
}
```
- https://pawelgrzybek.com/til-the-power-of-json-stringify-replacer-parameter/
```
const dude = {
    name: "Pawel",
    friends: new Set(["Dan", "Pedro", "Mr Gregory"])
};
const dudeStringified = JSON.stringify(dude, (key, value) =>
    value instanceof Set ? [...value] : value
);

console.log(dudeStringified);
// {"name":"Pawel","friends":["Dan","Pedro","Mr Gregory"]}
```
### Get Unique Values of an Array
```
var j = [...new Set([1, 2, 3, 3])]
>> [1, 2, 3]
```
## Others general...

### Create Empty Objects
Sure you can create an object that seems empty with {}, but that object still has a __proto__ and the usual hasOwnProperty and other object methods. There is a way, however, to create a pure "dictionary" object:
```
let dict = Object.create(null);

// dict.__proto__ === "undefined"
// No object properties exist until you add them
```
### Assign default values to object use Object.assign
```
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
```

### Convert arrays element types:
// number to strings
var strArr = [1,2,3,4,5].map(String);
// ["1","2","3","4","5"]

https://blog.bitsrc.io/6-tricks-with-resting-and-spreading-javascript-objects-68d585bdc83

### Dynamically Exclude Properties : Create function which receive a model a remove an attribute from this model, and return another function.

    const removeProperty = (prop) => ({ [prop]: _, ...rest }) => rest;
	//                      ----        ------
	//                           \   /
	//                   dynamic destructuring

	const getInvalidPayload = (payload) => {
		const removeOrgId = removeProperty('orgId');//orgId is the field that we want to remove from the model
		return removeOrgId(payload);
	}

### check that property exists in a inner object
```
 - ${deploymentSpec.metadata.name} will fail if deploymentSpec is undefined
 - ${((deploymentSpec || {} as any).metadata || {} as any).name} will not fail

or using destructuring:

var results;
if(data && data.hits && data.hits.hits && data.hits.hits && data.hits.hits.results) {
    results = data.hits.hits.results;
} else {
    results = [];
}
    --->
const {data: {hits: {hits: results = []} = {}} = {}} = response;
```
### Print all array members specific property in one line:
 - this.logger.info(`Pod(s) status successfully received ${podsStatusPerFlow.map(({ phase }) => phase).join(',')}`);

### Convert map/array into object (es2019)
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

### Parsing

lodash loops objects property while native filter/map loops maps
```
use filter to exclude a member of an arrays: myArray.filter((property:string)=>{ return property.name==='coucou'})
use Object.keys(obj).forEach((property:string)=>{}) to loop key object
use let keys = Array.from( myMap.keys() ); to get array containing a map keys
use _.forEach(obj, (property:ValueType)=>{}) to loop values object
use myArray.map((itemMember:type)=>{return itemMember +1}) to transform existing array
find
reject
```

### Short if (with one condition only)
```
response.categorySuggestions?.length > 0 ? ...yourCode... : null 
```
is equivalent
```
response.categorySuggestions?.length > 0 ? && ....yourCode...
```

## Array operations
```
shift = Remove the first item of an array
push = Add a new item to an array
pop = Remove the last element of an array
unshift = Add new items to the beginning of an array
```
### Reduce
```
export const displayGlobalDiscountRibbon = (discounts: Discount[]): boolean => {
  const result = discounts?.reduce(
    (accumulator: [number, boolean], item: Discount): [number, boolean] => {
      if (item.discountType === DiscountType.GLOBAL_DISCOUNT) {
        return [item.discountPercentage, true];
      }
      if (item.discountType === DiscountType.IRU_DISCOUNT) {
        return [item.discountPercentage, accumulator[0] > item.discountPercentage];
      }
      return [0, false] as [number, boolean];
    },
    [0, false]
  );
  return result?.[1] ?? false;
};
```

# TS

### Pair object definition:
```
{ [id: string]: number; }
Record<string, number>

empty object {} is represented by Record<string, never>
```
### Map
```
var arr : { [key:string]:number; } = {};
var arr = new Map<string, any>();
```
### Get function arguments as an array
```
style('opacity', (...args)=> {
                let index = args[1];
				});
```

### Singleton
```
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

```
## Types

### Create conditional type
```
type LoginAction = 
 | { type: string}
 | { type: 'myField', fieldName: string, payload: string}
```
It means if the type is 'myField' then it must has two more properties in LoginAction

### Check type

* primitive type
```
if (typeof error === 'string') 
```
* Complex type
```
if (error instanceof Error 
```

### Create type with only one key of other existing type
```
asyncSetState = <K extends keyof ChooseNewDeviceState>(newState: Pick<ChooseNewDeviceState, K>): Promise<void> => {....
```
means that newState is a type with only one key of existing type ChooseNewDeviceState
* Pick<ChooseNewDeviceState, K> ==> indicates that we take a part of type ChooseNewDeviceState with keys as K
* K extends keyof ChooseNewDeviceState ==> keyof ChooseNewDeviceState enumerates all the keys of ChooseNewDeviceState, and 'K extends ' means that we make sure that the key K of Pick<ChooseNewDeviceState, K>, is guaranteed to be on of the key returned by keyof
# Rx/JS

 * use switMap if the return value is an observable
 * use map when you return an object which is not an observable
 * dont do switchMap(() return of('something')) but use instead map(()=> return 'something')
