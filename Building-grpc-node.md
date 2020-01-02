# Building grpc-node

[gRPC for Node.js](https://grpc.io/) is a modern open source high performance RPC framework that can run in any environment. The instructions provided below specify the steps to build grpc-node(v1.24.2) on Linux on IBM Z for following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites: