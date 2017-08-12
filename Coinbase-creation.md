In trying to understand the coinbase transaction, we have to recall that in bitcoin, the coinbase transaction is the transaction used to pay the miner.  In Sia, the coinbase transaction is an artibrary transaction used for compatibility and support of high volume miners.  The miners are paid through a special transaction type specifier called MinerPayout.

The coinbase arbitrary transaction data consists of concatenating coinb1, extranonce1, entranonce2, and coinb2.
1. Coinb1 - (xxx btyes)this is an arbitrary string of values, potentially unique to the pool
2. Extranonce1 - (xxx bytes)this is a unique per connection value given to each miner to separate their work space from other miners.
3. Extranonce2 - (size set by pool) this is filled in by the miner, as an overflow as it iterates trying to find a solution to the hash.
3. Coinb2 - (xxx bytes)this is an arbitrary string of values, potentially unique to the pool

Coinb1, Entranonce1, the size of Extranonce2 and Coinb2 are given to the miner during the mining.notify message. The miner will use the extranonce2 value (which it determines) plus the timestamp to give it a range of unique hashs to try to solve.