The intent of this document is to produce / replicate the sequence of events that go into the successful creation of a new block by a remote miner over the stratum protocol.  This will be demonstrated by the pool (P) and two clients (C1 & C2).

Our starting assumption is with a given existing block (B) and some arbitrary number of transactions (T) which are valid but not yet part of a mined block.

(C1) connects to the pool and sends a "mining.subscribe" [message](https://en.bitcoin.it/wiki/Stratum_mining_protocol#mining.subscribe). (P) replies with the pool default starting difficulty (mining.difficulty), a unique client id (mining.notify), a starting extranonce1 value and the size of the extranonce2 parameter.

(C1) then sends a "mining.authorize" [message](https://en.bitcoin.it/wiki/Stratum_mining_protocol#mining.authorize). This message can contain a userid and optional password.  The userid can be a wallet address, or a userid (providing a translation through an external mapping to a wallet address).  Often there is also a separator (./_) and a worker id. This allows end users to look at statistics by individual worker.  (P) acknowledges, possibly failing is the password is not good, or the wallet address is invalid.  Primarily the (P) has to tie the wallet address to the unique client id.

(P) then sends the first (of potentially many) "mining.notify" [messages](https://en.bitcoin.it/wiki/Stratum_mining_protocol#mining.notify). This message contains:
1. Job ID - a unique id for this particular request
2. Hash of Previous Block - for Sia, this may be just the parent block id???
3. Generation T1 - (C) inserts ExtraNonce1 and ExtraNonce2 after this section of the transaction data
4. Generation T2 - (C) appends this after the two extranonce values.
5. List of Merkle Branches - this represents the current transactions in the unsolved block
6. Block version number - for Sia, this is currently an empty string
7. Network Difficulty - the current network difficulty
8. Current Time - 64 bit number for Sia (32 time_t - seconds since epoch, left shifted 32 bits)
9. Clean Jobs. If true, miners should abort their current work and immediately use the new job. If false, they can still use the current job, but should move to the new one after exhausting the current nonce range.

Separate discussion of bullets 3,4 and 5 are on this [page](https://github.com/petabyte-storage/Sia/wiki/Coinbase-creation).

(C2) other clients can connect and go through the same process.  Eventually, especially with low enough pool difficulty, some client submits a share.

(C2) sends a "mining.submit" [message](https://en.bitcoin.it/wiki/Stratum_mining_protocol#mining.submit). The message contains:
1. Worker Name - this is the same userid that was used in the authorize message
2. Job ID - this matches the jobid used in the notify message
3. ExtraNonce2 - this was the extranonce value used with the nonce and extranonce1 to solve the hash
4. nTime - time the hash was solved
5. nOnce - nonce used to solve the hash.

(P) 

To be continued... :)