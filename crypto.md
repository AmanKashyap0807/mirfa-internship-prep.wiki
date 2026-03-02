```ts
import { createCipheriv, createDecipheriv, randomBytes, randomUUID } from "crypto";
```

## createCipheriv
create an encryption object using a specific algorithm, key, and initialization vector (IV)
create cipher object that performs symmetric encryption

it does not encrypt immediately
it prepares an encryption engine with the specified algorithm, key, and IV

### function signature
```ts
createCipheriv(algorithm, key, iv)
```

#### Argument 1 : algoritham
```ts
"aes-256-gcm"
```
```
| aes | advanced encryption standard | which encryption algo to use |
| 256 | key size | 256 bits |
| gcm | galois/counter mode | mode of operation |
```

#### Argument 2 : key
secret used for encryption and decryption
```ts
const key = randomBytes(32);
```
same key required for decryption
match the key size with algorithm

#### Argument 3 : iv
it is random value that ensures that the same plaintext encrypts differently every time
```ts
const iv = randomBytes(16);
```

### What happens Internally?
```ts
const cipher = createCipheriv("aes-256-gcm",key,iv);
```
<ol>
    <li>select aes -256 algo</li>
    <li>configure it in gcm mode</li>
    <li>loads key and iv</li>
    <li>prepare internal block buffers</li>
    <li>returns cipher object</li>
</ol>

then we call 
```ts
cipher.update(data)
cipher.final()
```

update() : encrypts the data
final() : returns the encrypted data

## createDecipheriv
for decription part

### Decryption flow
```ts
const decipher = createDecipheriv("aes-256-gcm",key,iv);
decipher.update(data)
decipher.final()
```

## randomBytes
generate cryptographically secured random bytes
cryptographically secured?? : unpredictable, not reproducible, resistant to statistical attack.

### How it works internally?
node js doesn't invent randomness
it asks the operating system
based on cpu timing, disk timing, network jitter and hardware entropy source

### why size matters?
```ts
randomBytes(32) // 256 bits
randomBytes(16) // 128 bits
```
more bytes = more randomness = harder to guess

### why not math.random()?
it's
preictable
seedbased
not secure
can be brute forced

## randomUUIS()??
generate UUIS v4

### UUID ?
universally unique identifier

### use?
for unique id generation
database identifier
order ID

## Note :
Entropy = unpredictability
more entropy = more randomness = harder to guess
UUID v4 entropy = 122 random bits and 6 for version and variant

**randomBytes are more secure means more entropy than randomUUID**