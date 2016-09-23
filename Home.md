The instructions provided below specify the steps to build  Warden Root Filesystems on Linux on the IBM z Systems for Ubuntu 16.04

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

#### Building and Installing Rootfs

##### Step 1 : Install the Dependencies
```
sudo apt-get update
sudo apt-get install aufs-tools git make build-essential
```
##### Step 2 : Checkout the code from repository
```
cd /<source_root>/
git clone https://github.com/cloudfoundry/stacks.git
cd /<source_root>/stacks
```

##### Step 3 : Modify following files

 1. Makefile


    *  `/<source_root>/stacks/Makefile`, add s390x support.
        ```diff
   	
	@@ -6,6 +6,9 @@	ifeq ("$(arch)","ppc64le")
        docker_image := "ppc64le/ubuntu:trusty"
        docker_file := cflinuxfs2/Dockerfile.$(arch)
        $(shell cp cflinuxfs2/Dockerfile $(docker_file))
        $(shell sed -i 's/FROM ubuntu:trusty/FROM ppc64le\/ubuntu:trusty/g' $(docker_file))
        + else ifeq ("$(arch)","s390x")
        +        docker_image := "s390x/ubuntu:16.04"
        +         docker_file := cflinuxfs2/Dockerfile.$(arch)
        else  
      ```

2 . install-packages.sh
 

    *  `/<source_root>/stacks/cflinuxfs2/build/install-packages.sh`, add s390x support.
         ```diff
             
@@ -11,6 +11,9 @@  function install_mysql_so_files() {
    mysqlpath="/usr/lib/x86_64-linux-gnu"
    if [ "`uname -m`" == "ppc64le" ]; then
        mysqlpath="/usr/lib/powerpc64le-linux-gnu"
    fi
+    if [ "`uname -m`" == "s390x" ]; then
+       mysqlpath="/usr/lib/s390x-linux-gnu"
+    fi
    apt_get install libmysqlclient-dev
    tmp=`mktemp -d`
    mv $mysqlpath/libmysqlclient* $tmp
    apt_get remove libmysqlclient-dev libmysqlclient18
    mv $tmp/* $mysqlpath/

@@ -57,7 +60,7 @@ libclass-accessor-perl
 libcups2
 libcurl3
 libcurl3-dev
-libcwidget3
+libcwidget3v5
 libdatrie1
 libdirectfb-1.2-9
 libdjvulibre-dev
@@ -66,7 +69,7 @@ libdjvulibre21
 libdrm-intel1
 libdrm-nouveau2
 libdrm-radeon1
-libept1.4.12
+libept1.5.0
 libfuse-dev
 libfuse2
 libgd2-noxpm-dev
@@ -77,17 +80,15 @@ libgtk-3-0
 libgtk-3-common
 libicu-dev
 libilmbase-dev
-libilmbase6
+libilmbase12
 libio-string-perl
 liblapack-dev
 libmagickcore-dev
 libmagickwand-dev
-libmariadbclient-dev
 libncurses5-dev
 libnl-3-200
 libopenblas-dev
 libopenexr-dev
-libopenexr6
 libpango1.0-0
 libparse-debianchangelog-perl
 libpcre3-dev
@@ -95,7 +96,7 @@ libpixman-1-0
 libpq-dev
 libreadline6-dev
 libsasl2-modules
-libsigc++-2.0-0c2a
+libsigc++-2.0-0v5
 libsqlite-dev
 libsqlite3-dev
 libssl-dev
@@ -103,8 +104,7 @@ libsub-name-perl
 libsysfs2
 libthai-data
 libthai0
-libts-0.0-0
-libxapian22
+libxapian22v5
 libxcb-render-util0
 libxcb-render0
 libxcomposite1
@@ -142,7 +142,6 @@ tasksel
 tasksel-data
 tcpdump
 traceroute
-tsconf
 ttf-dejavu-core
 unzip
 uuid-dev
@@ -152,6 +151,9 @@ zip
 if [ "`uname -m`" == "ppc64le" ]; then
 packages=$(sed '/\b\(libopenblas-dev\|libdrm-intel1\|dmidecode\)\b/d' <<< "${packages}")
 ubuntu_url="http://ports.ubuntu.com/ubuntu-ports"
+elif [ "`uname -m`" == "s390x" ]; then
+packages=$(sed '/\b\(libopenblas-dev\|libdrm-intel1\|dmidecode\)\b/d' <<< "${packages}")
+ubuntu_url="http://ports.ubuntu.com/ubuntu-ports"
 else
 ubuntu_url="http://archive.ubuntu.com/ubuntu"
 fi
 ```

##### Step 4 : Create a new file  ` /<source_root>/stacks/cflinuxfs2/Dockerfile.s390x ` with the below contents
```
FROM s390x/ubuntu:16.04

ADD build /tmp/build
ADD assets /tmp/assets

RUN mkdir -p /var/lib/resolvconf && touch /var/lib/resolvconf/linkified && \
bash /tmp/build/configure-locale-timezone.sh && \
bash /tmp/build/install-packages.sh && \
bash /tmp/build/generate-all-locales.sh && \
bash /tmp/build/install-ruby.sh 2.2.4 && \
bash /tmp/build/configure-core-dump-directory.sh && \
bash /tmp/build/configure-firstboot.sh && \
useradd -u 2000 -mU -s /bin/bash vcap && \
mkdir /home/vcap/app && \
chown vcap /home/vcap/app && \
ln -s /home/vcap/app /app && \
rm -rf /tmp/*

```

##### Step 5 : Create a tarball of Rootfs
```
make
```


