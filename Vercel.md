Tradition : server running 24 by 7 even when no request sent
Vercel : API is converted into serverless functions

## Deployment flow

### Build phase
detect package.json
seens node js project
install dependencies
run typescript compiler

### Routing & entry
detect entry point like index.ts

### Execution ( req bridge )
in normal local server node js listen for req
in vercel, vercel's infrastructure listens for req
it get req, creates node req and res objects
pass it to exported funcion

### Fastify integration 
code inject object into fastify and for function it feels it's normal request coming

## Optimize Fastify API for Vercel

### Minimizing Cold Starts
delay which vercel takes to start function from scratch
fastify is extremely fast in startup and lightweight
using global cache for warming for conneciton like db

### Database connection management
Creating one mongoclient for each request is expensive
so create one mongoclient and reuse it
**MongoClient??** when we create it, it automatically opens pool of connections usually 10 to 100 to the database,
multiple connection request comes it handles parallaly 
if we create one for each request it will create 1000s of connection and db will crash also it will take time for connection creation each time

### Edge compatibility & CORS
vercel has server all over the world
CORS : cross otigin resource sharing 
fastify/cors allow cors and only to allowed origin not to all

## app.listen() vs default handler?

Socket opening : opeing door for the system connection IP to allow traffic

app.listen(3000) : to OS open port 3000 for incoming connections

In local : app.listen listen for connection, managed by local, hits computer directly
In vercel : vercel global infra handle socket, automatically managed, connections hits vercel gateway

## POST /tx/encrypt

1. input validation for clientID is non empty and payload is valid object *prevent receiving garbage data and crashing server*

2. call to encryptPayload function -> gives TxSecureRecord

3. repo.save(record) -> abstraction repository handle -> db save



