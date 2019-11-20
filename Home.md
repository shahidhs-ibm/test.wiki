Building Knative

Knative is a Kubernetes-based platform to build, deploy, and manage modern server-less workloads. The instructions provided below specify the steps to build Knative(v0.10.0) on Linux on IBM Z for following distributions:
RHEL (7.4, 7.5, 7.6, 8.0)
SLES (12 SP4, 15)
Ubuntu (16.04, 18.04, 19.04)

General Notes:
Below steps should be performed as root user.
A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

Prerequisites:
Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. You may use the same instructions for RHEL (7.4, 7.5, 7.6) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/). When using static binaries for Docker, ensure to run docker as a service.

Istioctl and its associated binaries -- Instructions for building can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio)

Istio integrated with Kubernetes -- Instructions can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-with-Kubernetes)


