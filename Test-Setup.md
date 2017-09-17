In the long term, we would like to have support in the ant-farm to create various pool scenarios for testing.  In the meantime, I wanted to document what I am using and how I am testing so others can duplicate it and do some testing/experimenting/learning on their own.

### Building the tools
Obviously you need a current checked out version of the code.  Although there are other ways to do this, I have our repository checked out in the NebulousLabs/Sia directory, rather than its own.  This allows all the external references to just work, rather than changing the code to match a different location.  If there is an easier or cleaner way to do this, let me know and we can update this.

Once you have the code, you want build a debug build:
```
$ make
```
From here, I have two experimental directories I work with.  One is called sia and is the mainnet blockchain.  If you want to use this, you need to compile the tools with the right flags:
```
$ make release-std
```
This is slower to use since both the timings are the same as the release mode, and you have to sync the whole block chain.  It does give a different perspective and I have found issues doing this I would not have found with the debug builds.

### Running the daemon
So going back with the debug build, I do the following to start it up:
```
$ cd ~/experiments
$ ~/go/bin/siad  -M pcgt -d ./sia-debug/ --no-bootstrap
```
So the modules flags listed are the current minimum you need to include.  I expect that when I am finished the accounting support, we will also need to include the wallet module.  The directory I use to store everything in this case is ~/experiments/sia-debug. You will need this if you want to look at any of the log files created.

### Using siac
Now that we have the daemon running, we want to make sure it is synced.  At this point if a client connects before we are synced, things break.
```
$ ~/go/bin/siac
Synced: Yes
Block:      0000000034f55da47c2040d43458c5c26db30192800e88e9e95d64739d60ea37
Height:     2745
Target:     [0 0 7 78 117 167 246 33 225 5 174 90 161 37 85 193 40 125 48 35 75 44 209 40 218 163 30 21 149 79 103 44]
Difficulty: 2296209
```
My debug directory has a few blocks in it already, but the important line is the `Synced: Yes`

At this point we can start looking at pool commands.  You can start with:
```
$ ~/go/bin/siac pool
Pool status:
Mining Pool:   off
Pool Hashrate: 0 GH/s
Blocks Mined: 0

Pool config:
Pool Name:
Pool Accepting Shares   false
Pool Stratum Port       3333
Operator Percentage     0.00 %
Operator Wallet:        000000000000000000000000000000000000000000000000000000000000000089eb0d6a8a69
```
This is basically a new setup.  You then modify things like your pool name:
```
$ ~/go/bin/siac pool config name "Darval's Test Pool"
$ ~/go/bin/siac pool
Pool status:
Mining Pool:   off
Pool Hashrate: 0 GH/s
Blocks Mined: 0

Pool config:
Pool Name:              Darval's Test Pool
Pool Accepting Shares   false
Pool Stratum Port       3333
Operator Percentage     0.00 %
Operator Wallet:        000000000000000000000000000000000000000000000000000000000000000089eb0d6a8a69
```
Currently you can also set the stratum port (and it works) and the operator wallet.  When we create a new block, we actually put the pool name in the arbitrary transaction we use for the coinbase and we use the operator wallet for the minerpayout.  The last will change as the accounting gets implemented.

We will look at more siac commands once we have a client or two connected.

### Client connections
At the present time, I have been testing this pool with [ccminer](https://github.com/KlausT/ccminer) and [marlin](https://github.com/SiaMining/marlin).
Note my pool host ip address is 67.207.162.195, you can change that to where ever you are running your pool.
You should also change the `-u` to one of your own sia wallet addresses.

For ccminer, I start it like this:
```
./ccminer -asia -o stratum+tcp://67.207.162.195:3333 -u 49e0a54a9b2f6893aacc81b34c5575bac6ab2ec0c48973724c9c71d7c8e97894a7c878032bdc.venus
```
For marlin, I start it like this:
```
./marlin -H 67.207.162.195:3333 -v -u ac3759ebc6651b7cf3922cc12e1b41c0f07d3a7b92ace0c60b926bf7248b48ea54545ecefddd.`hostname`
```
Note in both cases, the username is a valid wallet address (yes, we check that it is valid) followed by a worker name (your choice of name - you can see for marlin I use the hostname of my miner)

### More siac commands
Now that we have clients connected, let's see what siac can tell us:

```
$ ~/go/bin/siac pool clients
Clients List:

Number of Clients: 2
Number of Workers: 2

                         Client Name                                         Blocks Mined
49e0a54a9b2f6893aacc81b34c5575bac6ab2ec0c48973724c9c71d7c8e97894a7c878032bdc 5
     Worker Name      Last Share Time
 venus                 0.19 seconds ago
ac3759ebc6651b7cf3922cc12e1b41c0f07d3a7b92ace0c60b926bf7248b48ea54545ecefddd 1
     Worker Name      Last Share Time
 mars                  13.41 seconds ago
```
You can also drill into more info for a given client:
```

Client Name: 49e0a54a9b2f6893aacc81b34c5575bac6ab2ec0c48973724c9c71d7c8e97894a7c878032bdc
Blocks Mined: 20

                    Per Current Block           Per Current Session
Worker Name         Shares    Stale   Invalid   Shares    Stale   Invalid     Blocks Found   Last Share Time
venus                    0        1         1       20       12        12               20    2.29 seconds ago
```

Note we get a lot of stale shares when I have easy blocks (test net) and fast GPU based miners. 

### Log files
I am trying to keep the logs files in some semblance of order.  They are broken into pool.log and stratum.log, then client and worker logs as appropriate.  They still need improvement in terms of what gets logged where:
```
$ find sia-debug/pool -name \*.log
sia-debug/pool/clients/49e0a54a9b2f6893aacc81b34c5575bac6ab2ec0c48973724c9c71d7c8e97894a7c878032bdc/client.log
sia-debug/pool/clients/49e0a54a9b2f6893aacc81b34c5575bac6ab2ec0c48973724c9c71d7c8e97894a7c878032bdc/venus.log
sia-debug/pool/clients/ac3759ebc6651b7cf3922cc12e1b41c0f07d3a7b92ace0c60b926bf7248b48ea54545ecefddd/client.log
sia-debug/pool/clients/ac3759ebc6651b7cf3922cc12e1b41c0f07d3a7b92ace0c60b926bf7248b48ea54545ecefddd/jupiter.log
sia-debug/pool/clients/ac3759ebc6651b7cf3922cc12e1b41c0f07d3a7b92ace0c60b926bf7248b48ea54545ecefddd/mars.log
sia-debug/pool/clients/ac3759ebc6651b7cf3922cc12e1b41c0f07d3a7b92ace0c60b926bf7248b48ea54545ecefddd/saturn.log
sia-debug/pool/pool.log
sia-debug/pool/stratum.log 
```