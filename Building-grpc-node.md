# Building grpc-node

[gRPC for Node.js](https://grpc.io/) is a modern open source high performance RPC framework that can run in any environment. The instructions provided below specify the steps to build grpc-node (v1.24.2) on Linux on IBM Z for following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the dependencies

- Install dependency packages

    * RHEL (7.5, 7.6, 7.7)

         ```shell
         sudo yum install -y gcc-c++ git make wget curl python
         ```

    * RHEL (8.0)

         ```shell
         sudo yum install -y gcc-c++ git make wget curl
         ```
         Install Python version 2.7.16 from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x)

    * SLES (12.4, 15.1)

         ```shell
         sudo zypper install gcc-c++ git-core make wget curl python
         ```

    * Ubuntu (16.04, 18.04, 19.10)

         ```shell
         sudo apt-get install -y gcc g++ git make wget python curl
         ```

- Install node

     ```shell
     cd $SOURCE_ROOT
     wget https://nodejs.org/dist/v13.3.0/node-v13.3.0-linux-s390x.tar.xz
     chmod ugo+r node-v13.3.0-linux-s390x.tar.xz
     sudo tar -C /usr/local -xf node-v13.3.0-linux-s390x.tar.xz
     export PATH=$PATH:/usr/local/node-v13.3.0-linux-s390x/bin
     ```

### Step 2: Download source code

```shell
git clone https://github.com/grpc/grpc-node.git
cd grpc-node/
git checkout grpc@1.24.2
git submodule update --init --recursive
```

### Step 3: Build source code

```shell
cd packages/grpc-native-core/
npm install --build-from-source --unsafe-perm
npm install --save-dev electron-mocha@8.1.2 (For RHEL 7.6 and Ubuntu 19.10 only)
```

### Step 4: Testing (Optional)
- Edit /<source_root>/grpc-node/run-tests.sh (For RHEL 7.5, 7.6, 7.7 Only):
     ```diff
     diff --git a/run-tests.sh b/run-tests.sh
     index 01e6741..37a8bfd 100755
     --- a/run-tests.sh
     +++ b/run-tests.sh
     @@ -26,7 +26,7 @@ set -ex
      cd $ROOT
     
      if [ ! -n "$node_versions" ] ; then
     -  node_versions="6 7 8 9 10 11 12"
     +  node_versions="6 7 8 9 10 12"
      fi
     
      set +ex
     
     ```

- Execute the test suite:
     ```shell
     cd /<source_root>/grpc-node/
     ./run-tests.sh
     ```

- Execute scenario test:

     [gRPC Node Quick Start](https://grpc.io/docs/quickstart/node)

### Reference
* [https://www.npmjs.com/package/grpc](https://www.npmjs.com/package/grpc)

