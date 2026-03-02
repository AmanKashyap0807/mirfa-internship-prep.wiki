## Promise?
A promise is a object whihc says it will return a value in future either success of failure
```
function getUse() : promise<User>{
    // return user
}
```

## Async??
function which return promise, better way for handling promises
``` 
async function getUser(){
    return ..
    <!-- anything return will be wrapped in promise -->
}
```

## Await?
to wait for a promise to resolve
used inside async function
```
async function getUser(){
    const user = await getUser();
    return user;
}
```

await can either return success or failure
for error handling we use try/catch

## try/catch?
```javascript
async function handler(req, reply) {
  try {
    const user = await getUser();
    reply.send(user);
  } catch (err) {
    // handle error
    reply.status(500).send({ message: "Something went wrong" });
  }
}
```

## Interface
compile time contract that defines the object
```ts
interface User {
  id: number;
  name: string;
  email: string;
}
```

## Type
```ts
type User = {
  id: number;
  name: string;
  email: string;
}
```

## Implements?
used when a class agreees to follow an interface 
```ts
class student implements User{
    constructor(name:string){
        this.name = name;
    }
}
```

## Type imports
```ts
import {TxSecureRecord} from "@mirfa/crypto"
```
need something for only type checking in compile time

## Type?
type shows the type of data or object like 
```ts
{
  id: number;
  name: string;
  email: string;
}
```
buffer return type : node type for representing raw bytes

## Type Alias?
giving a name to an object for a type
```ts
type User = {
  id: number;
  name: string;
  email: string;
}
```
Now the whole object can be defined by type User
withoud this we have to write the object structure every time

## Event loop
allows node js to perform non blocking asynchronous operations despite being single threaded.
It uses call stack, callback queue, event loop, libuv

### Call stack
js execute code
LIFO
single threaded
```js
console.log("A");
console.log("B");
```
A pushed to stack
execute
removed
B pushed to stack
execute
removed

### libuv
C library to handle async work
call stack does not handle it 

### Callback queue
after finising task by libuv it push callback to callback queue
it does not inturrept call stack
FIFO

### Event loop
continuously checks call stack and callback queue
if call stack is empty, it moves callbacks from callback queue to call stack

### Story
```js
console.log("Start");

setTimeout(() => {
  console.log("Timer Done");
}, 2000);

console.log("End");
```

start goes to call stack
call stack executes it
call stack remove start

setTimeout callback goes to libuv
libuv waits for 2 sec

end goes to call stack 
call stack executes it
call stack remove end

2 sec later
libuv push callback to callback queue

event loop sees call stack is empty and val in callback queue
moves callback to call stack
executes it
removes it

output : 
Start
End
Timer Done
