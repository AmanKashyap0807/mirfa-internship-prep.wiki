## Indexing gap
I am using id for identified which is unique but it's not indexed, so for millions entry it will take time to tranverse
```ts
db.transactions.createIndex({id:1},{unique:true});
```

## Test for real Mongo
implementation test the encryption logic and in memory test correctlly but test for the mongodb is not made so using docker some test can be made 

## storage strategy
in my implementation i have ised process.env.masterkey
but if server env is compromised key will be revealed
key managemetn service like AWS secrets manager and Hashicorp vault can be used as they directly inject the key in memory not in disk or env.

## master key management
we use one master key for dek wrapping
multiple version masker key can be used for different dek encryption

## use counter based nonce generation instead of randomBytes