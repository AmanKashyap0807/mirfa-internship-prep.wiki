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

