# Visa credit card server reusing identical nonces
Ref :  https://www.usenix.org/system/files/conference/woot16/woot16-paper-bock.pdf

184 HTTPS servers reusing identical nonce including VISA credit card server and stock exchange

if two different plain text is encrypted with same nonce then it is possible for hacker to get the key and decrypt the data

hacken monitor for nonce and reuse and recovers authentication key

***my implementation is not safe for this attack***
we use randombytes for random nonce generation

Random nonce: Generates a new random 96-bit value each time using system entropy. Creates collision risk via birthday paradox—you'll likely get a duplicate nonce after ~2^48 (281 trillion) messages, which is only 50% probability

Counter nonce: Starts at 0 (or random seed) and increments by 1 for each message: 0, 1, 2, 3... Guaranteed unique until you hit 2^96 messages.

but i think even for birthday paradox it is not possible in our system to hit 2^48 generation as it's only for payload transaction.
​
# Paper : GCM NONCE REUSE BUGS AS AN EXAMPLE OF EASY TO MISS CRYPTO IMPLEMENTATION ERRORS
Ref : https://www.ietf.org/proceedings/96/slides/slides-96-saag-3.pdf

Caller should not have access to nonce selection and no way to send or manipulate nonce

**My implementation is safe**

in encrypt function we use randombytes for nonce generation whic is in package and also the api check for the type of input before feeding it to encryption function if input is sending anything extra and suspicious it will throw error

Here are the learning from the paper :
1. None source must be counter/sequencial not random 
2. Nonce generation must be fully internal to crypto module, callers should not have access to nonce selection and no way to send or manipulate nonce
3. same key and nonce never repeats

