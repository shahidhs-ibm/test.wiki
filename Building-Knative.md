# Building Knative

[Knative](https://knative.dev/) is a Kubernetes-based platform to build, deploy, and manage modern server-less workloads. The instructions provided below specify the steps to build Knative(v0.10.0) on Linux on IBM Z for following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04, 19.04)

### _General Notes:_
* _Below steps should be performed as root user._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites:
* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.5, 7.6, 7.7) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/). When using static binaries for Docker, ensure to run docker as a service.
* Istioctl and its associated binaries -- Instructions for building can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio)
* Istio integrated with Kubernetes -- Instructions can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-with-Kubernetes)

### Step 1: Install the dependencies

Following the build instructions to build Istio and integrate with Kubernetes gets all necessary dependency packages installed.

- Check all Istio and Kubernetes pods are up (pods in 'istio-system' and 'kube-system' should be in Running state):
     ```shell
     kubectl get pods --all-namespaces
     ```

- Create a local registry to push images to:
     ```shell
     docker pull sinenomine/registry-s390x
     docker tag sinenomine/registry-s390x:latest s390x/registry:2
     docker run -it -d -p 5000:5000 s390x/registry:2
     export KO_DOCKER_REPO="localhost:5000/v0.7.0"
     ```

- Install go (If go installed version (from Istio build instructions) is lesser than 1.13 then install go version 1.13 or higher):
     ```shell
     wget https://dl.google.com/go/go1.13.linux-s390x.tar.gz
     tar -C /usr/local -xzf go1.13.linux-s390x.tar.gz
     export GOROOT=/usr/local/go
     export GOPATH=/<source_root>/
     export PATH=/usr/local/go/bin:$PATH
     ```

- Install go dependencies:
     ```shell
     cd $GOPATH
     go get -u github.com/golang/dep/cmd/dep
     go get -u github.com/google/ko/cmd/ko
     ```

## Build Knative

### Step 2: Build knative-build


- The knative-build provides the docker images which can be used as base image to build knative-serving and knative-eventing.


     ```shell
     mkdir ${GOPATH}/src/knative.dev
     cd ${GOPATH}/src/knative.dev
     git clone https://github.com/knative/build.git
     cd build/
     git checkout v0.7.0
     ./hack/release.sh --skip-tests --nopublish --notag-release
     docker tag ko.local/github.com/knative/build/build-base:latest localhost:5000/v0.7.0/ko.local/github.com/knative     /build/build-base:latest
     docker push localhost:5000/v0.7.0/ko.local/github.com/knative/build/build-base:latest
     ```


### Step 3: Build knative-serving
- Download the code:
     ```shell
     cd ${GOPATH}/src/knative.dev/
     git clone https://github.com/knative/serving.git
     cd serving/
     git checkout v0.10.0
     ```

- Edit .ko.yaml:
     ```diff
     diff --git a/.ko.yaml b/.ko.yaml
     index 5e5fb741..3ec72768 100644
     --- a/.ko.yaml
     +++ b/.ko.yaml
     @@ -1,4 +1,2 @@
     # Use :nonroot base image for all containers
     -defaultBaseImage: gcr.io/distroless/static:nonroot
     -baseImageOverrides:
     -  knative.dev/serving/vendor/github.com/tsenart/vegeta: ubuntu:latest
     +defaultBaseImage: localhost:5000/v0.7.0/ko.local/github.com/knative/build/build-base:latest

     ```

- Generate yaml, publish docker images and deploy knative-serving pods:
     ```shell
     ./hack/release.sh --skip-tests --nopublish --notag-release
     ko publish ./cmd/activator ./cmd/autoscaler ./cmd/autoscaler-hpa ./cmd/controller ./cmd/default-domain                                              ./cmd/networking/certmanager/ ./cmd/queue ./cmd/webhook
     kubectl apply -f serving.yaml -n knative-serving
     ```

- Check all knative-serving pods are up:
     ```shell
     kubectl -n knative-serving get pods
     ```

- Edit `vendor/knative.dev/test-infra/scripts/e2e-tests.sh` and `vendor/knative.dev/test-infra/scripts/presubmit-tests.sh` and remove **'-race'** keyword occurrences from these files.


- Execute unit tests (Optional):
     ```shell
     ./test/presubmit-tests.sh --unit-tests
     ```
	 Note: A test case failure is observered for TestAutoscalerPanicModeExponentialTrackAndStablize for s390x.

- Execute scenario test:

     [helloworld-go](https://github.com/knative/docs/tree/v0.10.x/docs/serving/samples/hello-world/helloworld-go)



### Step 4: Build knative-eventing
- download the code, build and deploy:
     ```shell
     cd ${GOPATH}/src/knative.dev/
     git clone https://github.com/knative/eventing.git
     cd eventing/
     git checkout v0.10.0
     cp ../serving/.ko.yaml .
     ./hack/release.sh --skip-tests --nopublish --notag-release
     kubectl apply -f eventing.yaml -n knative-eventing
     ```

- Check all knative-eventing pods are up:
     ```shell
     kubectl -n knative-eventing get pods
     ```

- Edit `vendor/knative.dev/test-infra/scripts/e2e-tests.sh` and `vendor/knative.dev/test-infra/scripts/presubmit-tests.sh` and remove **'-race'** keyword occurrences from the files.


- Execute unit tests:
     ```shell
     ./test/presubmit-tests.sh --unit-tests
     ```

- Execute scenario test:

     [helloworld-go](https://github.com/knative/docs/tree/v0.10.x/docs/eventing/samples/helloworld/helloworld-go)



## Reference
* [https://knative.dev](https://knative.dev)
* [https://www.ibm.com/cloud/learn/knative](https://www.ibm.com/cloud/learn/knative)
