In trying to understand the coinbase transaction, we have to recall that in bitcoin, the coinbase transaction is the transaction used to pay the miner.  In Sia, the coinbase transaction is an artibrary transaction used for compatibility and support of high volume miners.  The miners are paid through a special transaction type specifier called MinerPayout.

The coinbase arbitrary transaction data consists of concatenating coinb1, extranonce1, entranonce2, and coinb2.
1. Coinb1 - (variable but even number of btyes)this is an arbitrary string of values, potentially unique to the pool
2. Extranonce1 - (xxx bytes)this is a unique per connection value given to each miner to separate their work space from other miners.
3. Extranonce2 - (size set by pool) this is filled in by the miner, as an overflow as it iterates trying to find a solution to the hash.
3. Coinb2 - (8 bytes)this is an arbitrary string of values, potentially unique to the pool

Coinb1, Extranonce1, the size of Extranonce2 and Coinb2 are given to the miner during the mining.notify message. The miner will use the extranonce2 value (which it determines) plus the timestamp to give it a range of unique hashs to try to solve.

For this pools implementation, the Coinbase is less arbitrary than originally planned.  The Coinbase represents a marshaled Sia transaction of type "Arbitrary data".  When we start with the Arbitrary data part, we choose to put a space padded pool name in there.  This will allow future block explorers to see which pool mined this block. :)

The pool deals with the Coinbase at two times.  It must create and send Coinb1 and Coin2 to the miner before it starts.  To do this, it creates an arbitrary transaction and marshalls it with out the signature.  This is part of the marshaled transaction which is placed at the end of the transaction.  We can choose not to have one (which we do choose) but we must then say the size of the signature is 0, which is what we use the Coinb2 for (it is just a 64 bit zero).  However since we use the marshal function to create Coinb1, it includes a length field for the overall data.  Since we want this to include Extranonce1 and Extranonce2 as well as Coinb2, we modify this length field to include these fields (add 16 to the existing length).

The miner goes off and constructs this Coinbase with its Extranonce1 and Etranonce2 values and if it finds a block, it sends these values back.  At this point, the pool must construct the Coinbase with this data, and add it to the transaction list.  Since we modified the Coinb1 to handle the new size, this works cleanly.