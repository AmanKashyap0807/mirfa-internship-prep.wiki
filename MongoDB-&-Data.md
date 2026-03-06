NoSQL document oriented database
instead of tables and rows it stores json like documents (BSON : Binary JSON)

Collection : folder : A group of related document 
Document : file

connection string ( mongodb+srv://...) is used to connect to the database
new MongoClient(uri) is the bridge between the database and the application
then select the db

## Abstraction 
`transaction.repository.ts`
Create : save new encrypted record
Read : fetch record
Querying & searching 

## Why used Nosql instead of sql for mirga?

### Schema flexibility
transaction payloads might change structure in furutre so it allows different types of encrypted data withoud having to run complex migrations to change table columns.

### JSON Native 
fastify and node js work natively with json and mongodb stores data in BSON so no translation required.

### Horizontal Scaling
it can split across multiple server of db

## JSON v/s BSON
JSON is text based human readable format which is slow
BSON is binary based machine optimized format which is fast

## Indexing 
in my current implementation it is not using indexing as the name for it is _id in mongodb but i uses id, so it is not using indexing.
this way searching from 1 million object will be time taking 

```ts
db.transaction.createIndex({id:1},{unique:true});
```

indexing make a sorted list of id values which point to the actual location of the document and instead of normally travesing it uses Btree structure to find value in about 20 jumps

### Then why don't index everything not only id??
1. Write performance : everytime inserting one record mongo has to update index, more index mean slower write

2. Memory : index live in RAM for speed so more index mean more memory and db slows down significantly

## ACID Properties
Atomicity
Consistency
Isolation
Durability

## CRUD operations
Create : POST
Read : GET
Update : PUT
Delete : DELETE

## DB Schema :

Collection Name : transactions
shape is defined in package/crypto/src/index.ts
```ts
export type TxSecureRecord = {
  id: string; // transaction id
  clientId: string; // client id
  createdAt: string; // ISO timestamp

  payload_nonce: string; 
  payload_ct: string; //cipher text
  payload_tag: string; // GCM auth tag

  dek_wrap_nonce: string; // nonce used to wrap DEK
  dek_wrapped: string; // wrapped DEK
  dek_wrap_tag: string; // GCM auth tag for DEK wrapping

  alg: "AES-256-GCM"; // algorithm used for encryption
  mk_version: 1; // master key version
};
```

