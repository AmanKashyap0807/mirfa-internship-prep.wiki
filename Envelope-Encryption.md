encrypting data with a key and then encrypting that key with another key

## Two layer encryption
1. Payload encryption : random generated dek used to encrypt the actual user data
2. key encryption : dek is again encrypted using master key, called wrapping the key

### system design reason for two layer encryption
1. performance : encrypting large file with master key from remote storage hardware security module would be extremely slow,
encrypting with dek and then 32 byte dek is sent to hsm for encryptiong with master key reduce performace overhead

2. Key rotation : if master key is copromised only need to rewrap the dek's not the entire data

3. Blast radium control : dek is differnt for each data so if any one dek is leaked then only that transaction is exposed

## Implementation flow 
1. generate dek : `const dek = randomBytes(32)`
2. encrypt payload : dek + payloadnonce + payload = payload_ct + payload+tag
note : payload_tag is the tag which will be recalculated in decryption side for authenticity checking as per gcm mthod
3. wrap dek : masterkey + wrapnonce + dek = dek_wrapped+dek_wrap_tag

note : gcm work in two place also once when plain text is encrypted using dek produces payloadtag and second after final encryptiong by 
masterkey produces wrap tag as a whol tag

## what if master key is compromised??
Key rotation strategy (cryptographic agility) 
we have `mk_version : 1`
if version 1 is compromised we generate new version master key `mk_version : 2`
and then all entry in database rewraped using it means rewrapping using version 2
which means updating dek_wrapped and dek_wrap_tag