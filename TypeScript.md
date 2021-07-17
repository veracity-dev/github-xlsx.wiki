## Cheatsheet

### Types

Assigning Variables 

```typescript
//Number
let x = 42;
let exampleNumber:number = 66;

//String 
let exampleName: string = "Person1";

//Boolean
let exampleBoolean: boolean = false;

//Date
let exampleDate: Date = new Date(2021, 7, 17);

//Any
let exampleAny: any = "Can be anything";

//Array
let exampleArray1: string[] = ['index1', 'index2'];
let exampleArray2: Array<number> = [1,3];
let exampleArray3: number[] = [2,4];

//Enum
enum exampleEnum{
 RED,
 GREEN,
 BLUE,
}
let exampleEnum: exampleEnum = exampleEnum.GREEN;
console.log('exampleEnum :: ${typeof exampleEnum}');

//Null
let exampleNull: number = null;

//Tuple
//Similar to an array but different indexes have different types
let exampleTuple: [string, number];
```

Assigning Constant

```typescript
//const can be used instead of let in above types
const exampleConstNum: number = 99;
const exampleConstString: string = "Value";
```
Void Function

```typescript
function exampleVoid(msg: string): void {
console.exampleVoid(msg);
}

```
### Classes

Example class:

```typescript
class OrderLogic {
    constructor(public order: IOrder) { }
    getOrderTotal(): number {
        let sum: number = 0;
        for (let orderDetail of
this.order.orderDetails)
        {
            sum += orderDetail.price;
        }
        return sum;
    }
}

```
