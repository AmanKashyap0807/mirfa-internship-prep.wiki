***Where does the master key live???***

## generation and format 
`generate-master-key.mjs`
manual password is not strong enough, true randomness comes from operating system's entropy pool to prevent brute force attacks.
size : 64 hex character ( 32 bytes)

## storage strategy
in my implementation i have ised process.env.masterkey
but if server env is compromised key will be revealed
key managemetn service like AWS secrets manager and Hashicorp vault can be used as they directly inject the key in memory not in disk or env.

### what problem in server disk storage for master key??

if someone steals backup of server they get the key
local file inclusion vulnerability in vercel to get disk access

### how in memory is safer??
- no trace on disk : if hard drive stolen, but key never because it does not stay indisk
- memory isolation : os use address space layout randomization whihc makes it very difficult for a hacker to guess where in te ram your master key is?
- auto wiping : some kms zero out the memory means overwrite the key with zeroes as soon as the encryption is done so it does not sit in ram for to long


### flow
request hits encrypt endpoint
code request via internal api call to kms
kms send the key to server ram as a temporary buffer
encryption happens
overwrite in server ram stored key

