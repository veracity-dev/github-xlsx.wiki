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
let exampleArray: string[] = ['item1', 'item2'];
```

Assigning a Null Value 

```typescript
//Null
let exampleNull: number = null;
```

Assigning a Tuple

```typescript
//Tuple
let exampleTuple: [string, number];
```

Assigning Constant

```typescript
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
