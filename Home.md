


# Building CoreDNS

The instructions provided below specify the steps to build CoreDNS version 011 on Linux on IBM Z for the following distributions:

* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 17.04)

### Prerequisites
  * Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)

        sudo yum install -y git make wget tar bind-utils

* SLES (12, 12 SP1, 12 SP2)

        sudo zypper install -y git make wget tar bind-utils

* Ubuntu (16.04, 17.04)    

        sudo apt-get install -y git make tar wget dnsutils

#### Step 2: Build and install CoreDNS

 * Setup Environment variable and source folder to build the package

        export GOPATH=/<source_root>/
        mkdir -p $GOPATH/src/github.com/coredns/

 * Download CoreDNS source code

        cd $GOPATH/src/github.com/coredns/
        git clone https://github.com/coredns/coredns.git
        cd coredns
        git checkout v011


* Build CoreDNS

        cd $GOPATH/src/github.com/coredns/coredns
        go get ./...
        go build
        export PATH=$GOPATH/src/github.com/coredns/coredns:$PATH

_**Note:** `go build` command should yield a coredns binary._



#### Step 3: Testing (Optional)

      
* Make changes to `$GOPATH/src/github.com/coredns/coredns/Makefile`

```diff
@@ -15,7 +15,7 @@ check: fmt core/zmiddleware.go core/dnsserver/zdirectives.go godeps

 .PHONY: test
 test: check
-       go test -race -v ./test ./middleware/...
+       go test -v ./test ./middleware/...

 .PHONY: testk8s
 testk8s: check
```
* Run test cases
```
cd $GOPATH/src/github.com/coredns/coredns
make test
```
_**Note:** Following failures are observed :_
* `TestLookupCache` from github.com/coredns/coredns/test module
* `TestLookupDoubleWildcard` , `TestLookupApexWildcard` and `TestLookupMultiWildcard ` from github.com/coredns/coredns/middleware module

The above failures are also observed on Intel x86 and can be ignored.

#### References: 
https://coredns.io/2017/07/24/quick-start/   
https://github.com/coredns/coredns/

