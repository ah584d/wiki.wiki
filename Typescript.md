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
### Partial map type
```
interface User {
  id: number;
  name: string;
  email: string;
}

type PartialUser = { [K in keyof User]?: User[K] };

const partialUser: PartialUser = {
  name: 'John Doe',
  email: 'john@example.com'
};

console.log(partialUser); // Output: { name: 'John Doe', email: 'john@example.com' }
```
### Enum
```
export const enumValueValidator =
  <T>(enumToScan: T) =>
  (token: unknown): token is T[keyof T] =>
    Object.values(enumToScan).includes(token as T[keyof T]);

export const getEnumKeyByValue =
  <T>(enumToScan: T) =>
  (token: unknown): keyof T | undefined =>
    Object.keys(enumToScan).find((key) => enumToScan[key as keyof T] === (token as T[keyof T])) as keyof T;

e.g. MyEnum[getEnumKeyByValue(MyEnum)('myStringValue') as keyof typeof MyEnum]
```
### Alternative to enum
```
export const MeasurementSystemValues = {
    IMPERIAL: 'imperial',
    METRIC: 'imperial',
} as const;

export type MeasurementKey = keyof typeof MeasurementValues;
export type MeasurementSystem = typeof MeasurementSystemValues[keyof typeof MeasurementSystemValues];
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

### Create conditional type (discriminated union)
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
if (error instanceof Error )
```
### Hand Made types

* export type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K]
}

### Create type with only one key of other existing type
```
asyncSetState = <K extends keyof ChooseNewDeviceState>(newState: Pick<ChooseNewDeviceState, K>): Promise<void> => {....
```
means that newState is a type with only one key of existing type ChooseNewDeviceState
* Pick<ChooseNewDeviceState, K> ==> indicates that we take a part of type ChooseNewDeviceState with keys as K
* K extends keyof ChooseNewDeviceState ==> keyof ChooseNewDeviceState enumerates all the keys of ChooseNewDeviceState, and 'K extends ' means that we make sure that the key K of Pick<ChooseNewDeviceState, K>, is guaranteed to be on of the key returned by keyof

### Object with key name variable
```
interface Items {
  [key: `item${number}`]: any;
}
```
### Conditionnal types
```
// Example: Using conditional types in TypeScript
type Check<T> = T extends string ? boolean : number;

const result1: Check<"Hello"> = true;
const result2: Check<42> = 42;
console.log(result1); // Output: true
console.log(result2); // Output: 42
```
### Coupling two interfaces fields between them [Interfaces with Inheritance]

```

interface Parent {
 field1: string;
 field2: string;
 field3?: boolean;
 field4?: {}
}

interface Child1 extends Parent {
  field3: never;
  field4: {};
}

interface Child2 extends Parent {
  field3: boolean;
  field4: never;
}

or 

interface Child1 extends Parent {
  field3: never;
  field4: never;
}

interface Child2 extends Parent {
  field3: boolean;
  field4: {};
}

type Child = Child1 | Child2;

By this way we must provide one of the option field3 or field4, but we can't omit both of them (things which was possible before this implementation because both are optional)
Another option is to use discriminated union

type Child = { field4: {}, field1: string, field2: string} | { field3: boolean, field1: string, field2: string };
```

### Decorator
```
function uppercase(target: any, propertyKey: string) {
  let value = target[propertyKey];

  const getter = () => value;
  const setter = (newValue: string) => {
    value = newValue.toUpperCase();
  };

  Object.defineProperty(target, propertyKey, {
    get: getter,
    set: setter,
    enumerable: true,
    configurable: true
  });
}

class Person {
  @uppercase
  name: string;
}

const person = new Person();
person.name = 'John Doe';
console.log(person.name); // Output: JOHN DOE
```