One of the fastest framework for building APIs
for Node.js

# Lifecycle and plugin system

everything is a plugin ( like adding a database connection, auth, set of routes)
to allow encapsulation and modularity, to hide
plugin is just a funciton

## Boot sequence 
1. registration of plugins
2. Loding in order of defination
3. Ready server

## Fastify instance
```ts
import fastify, {type FastifyInstance} from "fastify";
const app = fastify();
```
FastifyInstance is a type which is passes to plugin for itself to allow for use of 
fastify framework apis

## Env management

fastify itself uses dotenv to load environment variables behind the scene but on top of that while starting the server it uses schema validation to validate the environment variables
it means no need for manual validation of environment variables
server won't start if any env is not set

### dotenv
```ts
// operate dotenv
import 'dotenv/config';

import Fastify from 'fastify';
const app = Fastify();

// Need of casting as initially there were no validation check
const port = Number(process.env.PORT) || 3000;

app.listen({port},()=>{
    console.log(`Server running on port ${port}`);
});
```

### Fastify/env
uses JSON schema to define how env must look like

```ts
import fastifyEnv from '@fastify/env';
import Fastify from 'fastify';

const fastify = Fastify();

// Define Schema for env
const schema = {
    type : 'object',
    required : ['PORT','MONGO_URL'], // SERVER WON'T START IF NOT SET
    properties :{
        PORT : {
            type : 'number', //validation set for PORT to be a number globally
            default : 3000
        },
        MONGO_URL : {
            type : 'string',
            default : 'mongodb://localhost:27017'
        }   
    }
};

// Configure the plugin by setting option
const options = {
    confKey: 'config', // accessed via fastify.config
    schema: schema,
    dotenv: true // tells the plugin to also read the plugin from .env file
};

// Registering it
async function start(){
    await fastify.register(fastifyEnv,options);
    console.log(fastify.config.PORT);
}
```

## How Validation work?
Ajv library whihc performs type coercion.
if age is defined as number in schema and we pass "25" in env it will convert it to 25
but for "25a" it will throw error

## GET, POST, PUT, DELETE

### GET

| get | retrieve data | app.get() | request.query & request.params |

### POST

| post | create data | app.post() | request.body |

### PUT

| put | update data | app.put() | request.body & request.params |

### DELETE

| delete | delete data | app.delete() | request.params |

## Fastify API

### Factory patter

#### Dependency injection?
injecting dependency in a way that it can be reused and tested easily/ replaced easily

```ts
export function createApp({ repository }: AppDeps = {}): {
  app: FastifyInstance;
  repository: TransactionRepository;
}
```

for create app repository is DI it means when testing we can pass mock repository
for example post testing require to not add in db really so it can be used

### Repository Pattern

it create a abstraction layer between the logic and the database,
in our repo mirfa-challenge-intern repository/transaction.repository.ts is an example of it
it the the layer between logic ( index.ts ) and the database (mongo.ts)

**Benefit** of this is future maintainability means in case there in change in database from the mongo to any other then only the abstraction layer need to be changed

### Caching pattern

#### serverless
like vercel only runs when a request comes in and then goes to sleep
like a motion sensor light bulb

#### warm start 
vercel keep the server execution env warm after use for sometime so that next request can be served faster

### Encapsulated error handling

define custom AppError class instead of try/catch blocks use it with throw for consistent error response so that error can be retrieved from json error 

```ts
class AppError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message);
    this.name = "AppError";
  }
}
```

## Why Fastify for Vercel?
1. Low overhead : fastify is light weight and fast for vercel cold start
2. Plugin architecture : allow to add features in modular way
3. Schema validation : built in validation for request and response
4. JSON speed/ money saving : fastify is fast in serializing and deserializing JSON so less time to process request and less money to pay for it