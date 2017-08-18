# Introduction
Now that we have the bare minimum run path working, it is important to start documenting more of the big picture and where this project is heading.  This roadmap is a living document and will change as we progress and learn more of where we want it to go.
# Goal
The overall goal of this project is to provide a mining pool module to the sia daemon which will be part of the main distribution.  It will serve as a reference design for anyone want to implement their own mining pool.  It will also include some features that take advantage of its location as a core module in the sia daemon.
# Roadmap
## Immediate term
* Identify why 15% of blocks are not being accepted (bug)
* Create initial accounting framework
* ** Payment when block matures
## Near term
* Update antfarm to support mining pool testing
* Persistent data store for client/worker and block accounting data
* Vardiff support
* Increase testing and test coverage of the mining pool code
* Expand statistics endpoints and client code to monitory pool performance
## Long term
* Clean up code, refactor external/internal structure members and functions
* Set up external mining pool test site, initially on test net, eventually on main net
* Merge successful code into main Sia repo

