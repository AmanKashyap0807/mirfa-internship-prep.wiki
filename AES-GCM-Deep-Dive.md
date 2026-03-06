## AES-256 
advanced encryption standard
symmentric algoritham
usign 256 bit (32 byte) key for encryption

## GCM 
Galois/Counter mode
authentication tag for the cipher text
to prevent tampering
```ts
setAuthTag(payloadTag);
decipher.final();
```

***Above both privde authenticated encryption***
## Why authenticated encryption??
if cipher text is compromised the 16 byte seal se as authentication would be changes and that will throw authentication error due to tag mismatch

## How GCM authentication works

- During encryption : AES-GCM processes plaintext and uses a mathematical function called GHASH to create a unique 16 byte fingerprint (tag) based on the key , nonce, ciphertext.

- During decryption : `setAuthTag(payloadTag)` it gives the fingerprint back to the engine and decipher recalculated the fingerprint from the encrypted data and matched.

- The match : payload tag is mathed with the decipher generated auth tag and if it does not match it throws error

## Nonce 
Nonce : number used once ( <- rndomeBytes(12))
***Why only 12 bytes??***
standard recommendation by NIST (NIST SP 800-38D standard) ( the organization that defines these security reules)
**Reason** : GHASH works efficiently and best tradeof between computation type, complexity, speed and security

## Keys 

1. DEK : data encryption key (32 bytes) generate payload tag
even if hacker has the master key they can't decrypt the payload due to this dek required 

