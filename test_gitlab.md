# Building Gitlab-CE

The instructions provided below specify the steps to build Gitlab version 11-7-stable on Linux on IBM Z for following distributions:

* Ubuntu 18.04

### _**General Note:**_
* _When following the steps below please use a root user._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1 : Packages / Dependencies
#### 1.1) Install dependencies
* Ubuntu 18.04
```bash
apt-get update
apt-get install -y sudo vim build-essential zlib1g-dev libyaml-dev libssl-dev libgdbm-dev libre2-dev libreadline-dev libncurses5-dev libffi-dev curl openssh-server checkinstall libxml2-dev libxslt-dev libcurl4-openssl-dev libicu-dev logrotate rsync python-docutils pkg-config gettext cmake libcurl4-openssl-dev libexpat1-dev gettext libz-dev libssl-dev build-essential curl wget autoconf postgresql postgresql-client libpq-dev postgresql-contrib redis-server autoconf libtool libgoogle-perftools-dev protobuf-compiler unzip nodejs nginx
update-alternatives --set editor /usr/bin/vim.basic    
```
#### 1.2) Install git
```bash
#navigate to /<source_root>/ and run command
export CURDIR=$(pwd)
cd $CURDIR/
wget https://www.kernel.org/pub/software/scm/git/git-2.18.0.tar.gz
tar -xzf git-2.18.0.tar.gz
cd git-2.18.0/
./configure
make prefix=/usr/local all
make prefix=/usr/local install
```

#### 1.3) Install Ruby
* Install ruby from source 
    ```bash
    cd $CURDIR
    curl --remote-name --progress https://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.3.tar.gz
    echo 'f919a9fbcdb7abecd887157b49833663c5c15fda  ruby-2.5.3.tar.gz' | shasum -c - && tar xzf ruby-2.5.3.tar.gz
    cd ruby-2.5.3
    ./configure --disable-install-rdoc
    make
    make install
    ```
* Install the Bundler Gem:

    ```bash
    gem install bundler --no-document --version '< 2'
    ```
#### 1.4) Install Go
```bash
# Remove former Go installation folder
rm -rf /usr/local/go

cd $CURDIR
curl --remote-name --progress https://dl.google.com/go/go1.10.3.linux-s390x.tar.gz
echo '34385f64651f82fbc11dc43bdc410c2abda237bdef87f3a430d35a508ec3ce0d  go1.10.3.linux-s390x.tar.gz' | shasum -a256 -c - && sudo tar -C /usr/local -xzf go1.10.3.linux-s390x.tar.gz
ln -sf /usr/local/go/bin/{go,godoc,gofmt} /usr/local/bin/
go version
```

#### 1.5) Install Node
```bash
# install node v8.11.4
cd $CURDIR
wget https://nodejs.org/dist/v8.11.4/node-v8.11.4-linux-s390x.tar.xz
tar -C /usr/local -xf node-v8.11.4-linux-s390x.tar.xz
export PATH=$PATH:/usr/local/node-v8.11.4-linux-s390x/bin:/usr/local/go/bin
node --version
```
#### 1.6) Install Yarn
```bash
cd $CURDIR
wget https://github.com/yarnpkg/yarn/releases/download/v1.13.0/yarn-v1.13.0.tar.gz
tar -C /usr/local -xf yarn-v1.13.0.tar.gz
export PATH=$PATH:/usr/local/yarn-v1.13.0/bin
yarn --version
```

#### 1.7) Database
```bash
#Create a `git` user for GitLab:
adduser --disabled-login --gecos 'GitLab' git

#Start Postgres server
mkdir -p /usr/local/pgsql/data
chown postgres:postgres /usr/local/pgsql/data
sudo su -m postgres -c '/usr/lib/postgresql/10/bin/initdb -D /usr/local/pgsql/data --encoding=UTF8'
sudo su -m postgres -c '/usr/lib/postgresql/10/bin/pg_ctl -D /usr/local/pgsql/data -l /tmp/logfile start'

#Check if postgres is running
ps -aef | grep postgres
#Create a database user for GitLab
sudo -u postgres psql -d template1 -c "CREATE USER git CREATEDB;"
#Create the `pg_trgm` extension (required for GitLab 8.6+)
sudo -u postgres psql -d template1 -c "CREATE EXTENSION IF NOT EXISTS pg_trgm;"
#Create the GitLab production database and grant all privileges on database
sudo -u postgres psql -d template1 -c "CREATE DATABASE gitlabhq_production OWNER git;"
#Try connecting to the new database with the new user
sudo -u git -H psql -d gitlabhq_production
#Check if the `pg_trgm` extension is enabled
SELECT true AS enabled
FROM pg_available_extensions
WHERE name = 'pg_trgm'
AND installed_version IS NOT NULL;
```
    If the extension is enabled this will produce the following output:

    ```
    enabled
    ---------
    t
    (1 row)
    ```

* Quit the database session:

    ```sh
    gitlabhq_production> \q
    ```

#### 1.8) Redis

```bash 
# Configure redis to use sockets
cp /etc/redis/redis.conf /etc/redis/redis.conf.orig

# Disable Redis listening on TCP by setting 'port' to 0
sed 's/^port .*/port 0/' /etc/redis/redis.conf.orig | sudo tee /etc/redis/redis.conf

# Enable Redis socket for default Debian / Ubuntu path
echo 'unixsocket /var/run/redis/redis.sock' | sudo tee -a /etc/redis/redis.conf

# Grant permission to the socket to all members of the redis group
echo 'unixsocketperm 770' | sudo tee -a /etc/redis/redis.conf

# Create the directory which contains the socket
mkdir /var/run/redis
chown redis:redis /var/run/redis
chmod 755 /var/run/redis

# Persist the directory which contains the socket, if applicable
echo 'd  /var/run/redis  0755  redis  redis  10d  -' | sudo tee -a /etc/tmpfiles.d/redis.conf

# Activate the changes to redis.conf
service redis-server restart

# Add git to the redis group
usermod -aG redis git
```

## 2) Build google-protobuf gem
#### 2.1) Clone the source: 
```bash
cd $CURDIR
git clone https://github.com/protocolbuffers/protobuf.git
cd protobuf/
git checkout v3.6.1
```
#### 2.2)  Update file `$CURDIR/protobuf/ruby/ext/google/protobuf_c/upb.c` with the following contents:
```diff
@@ -6425,9 +6425,10 @@
 /* A simple "subclass" of upb_table that only adds a hash function for strings. */
 
 static upb_tabkey strcopy(lookupkey_t k2, upb_alloc *a) {
+  uint32_t len = (uint32_t) k2.str.len;
   char *str = upb_malloc(a, k2.str.len + sizeof(uint32_t) + 1);
   if (str == NULL) return 0;
-  memcpy(str, &k2.str.len, sizeof(uint32_t));
+  memcpy(str, &len, sizeof(uint32_t));
   memcpy(str + sizeof(uint32_t), k2.str.str, k2.str.len + 1);
   return (uintptr_t)str;
 }
@@ -6880,7 +6881,7 @@
          i1->array_part == i2->array_part;
 }
 
-#ifdef UPB_UNALIGNED_READS_OK
+#if defined(UPB_UNALIGNED_READS_OK) || defined(__s390x__)
 /* -----------------------------------------------------------------------------
  * MurmurHash2, by Austin Appleby (released as public domain).
  * Reformatted and C99-ified by Joshua Haberman.
```

#### 2.3) Update file `$CURDIR/protobuf/ruby/ext/google/protobuf_c/upb.h` with the following contents:
```diff
@@ -13,6 +13,7 @@
 #include <stdarg.h>
 #include <stdbool.h>
 #include <stddef.h>
+#include <byteswap.h>
 
 #ifdef __cplusplus
 namespace upb {
@@ -8515,6 +8516,7 @@
   UPB_ASSERT(bytes <= 5);
   memcpy(&ret, buf, bytes);
+  ret = bswap_64(ret);
   UPB_ASSERT(ret <= 0xffffffffffU);
   return ret;
 }
 
```

#### 2.4)  Update file `$CURDIR/protobuf/ruby/Rakefile` with the following contents:
```diff
@@ -34,7 +34,7 @@
     output_file = "lib/" + proto_file.sub(/\.proto$/, "_pb.rb")
     genproto_output << output_file
     file output_file => input_file do |file_task|
-      sh "../src/protoc -I../src --ruby_out=lib #{input_file}"
+      sh "./src/protoc -I../src --ruby_out=lib #{input_file}"
     end
   end
 end
@@ -64,7 +64,7 @@
     ext.cross_platform = [
       'x86-mingw32', 'x64-mingw32',
       'x86_64-linux', 'x86-linux',
-      'universal-darwin'
+      'universal-darwin', 's390x-linux'
     ]
   end
 
@@ -89,15 +89,15 @@
 genproto_output << "tests/test_import.rb"
 genproto_output << "tests/test_ruby_package.rb"
 file "tests/generated_code.rb" => "tests/generated_code.proto" do |file_task|
-  sh "../src/protoc --ruby_out=. tests/generated_code.proto"
+  sh "./src/protoc --ruby_out=. tests/generated_code.proto"
 end
 
 file "tests/test_import.rb" => "tests/test_import.proto" do |file_task|
-  sh "../src/protoc --ruby_out=. tests/test_import.proto"
+  sh "./src/protoc --ruby_out=. tests/test_import.proto"
 end
 
 file "tests/test_ruby_package.rb" => "tests/test_ruby_package.proto" do |file_task|
-  sh "../src/protoc --ruby_out=. tests/test_ruby_package.proto"
+  sh "./src/protoc --ruby_out=. tests/test_ruby_package.proto"
 end
 
 task :genproto => genproto_output
```

#### 2.5)  Update file `$CURDIR/protobuf/ruby/tests/test_ruby_package.proto` with the following contents:
```diff
@@ -2,6 +2,6 @@
 
 package foo_bar;
 
-option ruby_package = "A.B";
+//option ruby_package = "A.B";
 
 message TestRubyPackageMessage {}
 ```

#### 2.6) Build google-protobuf gem 
```bash
cd ruby/
cp /usr/bin/protoc ./src/
bundle
rake
rake clobber_package gem
cp pkg/google-protobuf-3.6.1.gem $CURDIR
```

## 3) Build GRPC gem
#### 3.1) Clone grpc source
```bash
cd $CURDIR
git clone https://github.com/grpc/grpc.git
cd grpc/
git checkout v1.15.0
cd tools/openssl
```
#### 3.2) Update file `$CURDIR/grpc/tools/openssl/use_openssl.sh` with the following contents::
```diff
@@ -21,22 +21,23 @@
 CC=${CC:-cc}
 
 # allow openssl to be pre-downloaded
-if [ ! -e third_party/openssl-1.0.2f.tar.gz ]
+if [ ! -e third_party/openssl-1.1.0g.tar.gz ]
 then
-  echo "Downloading https://openssl.org/source/old/1.0.2/openssl-1.0.2f.tar.gz to third_party/openssl-1.0.2f.tar.gz"
-  wget https://openssl.org/source/old/1.0.2/openssl-1.0.2f.tar.gz -O third_party/openssl-1.0.2f.tar.gz
+  echo "Downloading https://www.openssl.org/source/old/1.1.0/openssl-1.1.0g.tar.gz to third_party/openssl-1.1.0g.tar.gz"
+  wget https://www.openssl.org/source/old/1.1.0/openssl-1.1.0g.tar.gz -O third_party/openssl-1.1.0g.tar.gz
 fi
 
 # clean openssl directory
-rm -rf third_party/openssl-1.0.2f
+rm -rf third_party/openssl-1.1.0g
 
 # extract archive
 cd third_party
-tar xfz openssl-1.0.2f.tar.gz
+tar xfz openssl-1.1.0g.tar.gz
 
 # build openssl
-cd openssl-1.0.2f
-CC="$CC -fPIC -fvisibility=hidden" ./config no-asm
+cd openssl-1.1.0g
+#CC="$CC -fPIC -fvisibility=hidden" ./config no-asm
+CC="$CC" ./config no-asm
 make
 
 # generate the 'grpc_obj' directory needed by the makefile
```
* Run the script
    ```bash
    chmod +x use_openssl.sh
    ./use_openssl.sh
    ```
#### 3.2) Create a new file `Makefile.diff` with the following contents:
```diff
@@ -726,38 +726,12 @@
 OPENSSL_DEP :=
 OPENSSL_MERGE_LIBS :=
 ifeq ($(NO_SECURE),false)
-ifeq ($(EMBED_OPENSSL),true)
-OPENSSL_DEP += $(LIBDIR)/$(CONFIG)/libboringssl.a
-OPENSSL_MERGE_LIBS += $(LIBDIR)/$(CONFIG)/libboringssl.a
-OPENSSL_MERGE_OBJS += $(LIBBORINGSSL_OBJS)
+ifeq ($(EMBED_OPENSSL),false)
+OPENSSL_DEP += CURDIR/grpc/third_party/openssl-1.1.0g/libssl.a CURDIR/grpc/third_party/openssl-1.1.0g/libcrypto.a
+OPENSSL_MERGE_LIBS += CURDIR/grpc/third_party/openssl-1.1.0g/libssl.a CURDIR/grpc/third_party/openssl-1.1.0g/libcrypto.a
+OPENSSL_MERGE_OBJS += $(wildcard CURDIR/grpc/third_party/openssl-1.1.0g/grpc_obj/*.o)
 # need to prefix these to ensure overriding system libraries
-CPPFLAGS := -Ithird_party/boringssl/include $(CPPFLAGS)
-else ifneq ($(EMBED_OPENSSL),false)
-OPENSSL_DEP += $(EMBED_OPENSSL)/libssl.a $(EMBED_OPENSSL)/libcrypto.a
-OPENSSL_MERGE_LIBS += $(EMBED_OPENSSL)/libssl.a $(EMBED_OPENSSL)/libcrypto.a
-OPENSSL_MERGE_OBJS += $(wildcard $(EMBED_OPENSSL)/grpc_obj/*.o)
-# need to prefix these to ensure overriding system libraries
-CPPFLAGS := -I$(EMBED_OPENSSL)/include $(CPPFLAGS)
-else # EMBED_OPENSSL=false
-ifeq ($(HAS_PKG_CONFIG),true)
-OPENSSL_PKG_CONFIG = true
-PC_REQUIRES_SECURE = openssl
-CPPFLAGS := $(shell $(PKG_CONFIG) --cflags openssl) $(CPPFLAGS)
-LDFLAGS_OPENSSL_PKG_CONFIG = $(shell $(PKG_CONFIG) --libs-only-L openssl)
-ifeq ($(SYSTEM),Linux)
-ifneq ($(LDFLAGS_OPENSSL_PKG_CONFIG),)
-LDFLAGS_OPENSSL_PKG_CONFIG += $(shell $(PKG_CONFIG) --libs-only-L openssl | sed s/L/Wl,-rpath,/)
-endif # LDFLAGS_OPENSSL_PKG_CONFIG=''
-endif # System=Linux
-LDFLAGS := $(LDFLAGS_OPENSSL_PKG_CONFIG) $(LDFLAGS)
-else # HAS_PKG_CONFIG=false
-LIBS_SECURE = $(OPENSSL_LIBS)
-endif # HAS_PKG_CONFIG
-ifeq ($(DISABLE_ALPN),true)
-CPPFLAGS += -DTSI_OPENSSL_ALPN_SUPPORT=0
-LIBS_SECURE = $(OPENSSL_LIBS)
-endif # DISABLE_ALPN
-PC_LIBS_SECURE = $(addprefix -l, $(LIBS_SECURE))
+CPPFLAGS := -ICURDIR/grpc/third_party/openssl-1.1.0g/include $(CPPFLAGS)
 endif # EMBED_OPENSSL
 endif # NO_SECURE
 
```

* Apply patch to make changes

    ```bash
    sed -i "s|CURDIR|${CURDIR}|g" Makefile.diff
    patch $CURDIR/grpc/Makefile Makefile.diff
    ```
#### 3.3) Build GRPC source
```bash
cd $CURDIR/grpc/src/ruby/
git submodule update --init
cd $CURDIR/grpc/
make
```

#### 3.4) Update file `$CURDIR/grpc/src/ruby/ext/grpc/extconf.rb` with the following contents:
```diff
@@ -31,7 +31,7 @@
 
 ENV['AR'] = 'libtool -o' if RUBY_PLATFORM =~ /darwin/
 
-ENV['EMBED_OPENSSL'] = 'true'
+ENV['EMBED_OPENSSL'] = 'false'
 ENV['EMBED_ZLIB'] = 'true'
 ENV['EMBED_CARES'] = 'true'
 ENV['ARCH_FLAGS'] = RbConfig::CONFIG['ARCH_FLAG']
```

#### 3.5) Create local gem repository
```bash
cd $CURDIR/grpc
bundle install
mkdir -p $CURDIR/GEMREPO/repo/gems
cp /usr/local/lib/ruby/gems/2.5.0/cache/*.gem $CURDIR/GEMREPO/repo/gems
cp $CURDIR/google-protobuf-3.6.1.gem $CURDIR/GEMREPO/repo/gems/google-protobuf-3.6.1.gem
cd $CURDIR/GEMREPO/repo/
gem install builder
gem generate_index
```
#### 3.6) Build GRPC gem
```bash
cd $CURDIR/grpc/src/ruby
bundle clean --force
yes | gem uninstall --all --force
gem install bundler --no-document --version '< 2'
sed -i "s|https://rubygems.org|file:${CURDIR}/GEMREPO/repo|" $CURDIR/grpc/Gemfile
bundle install
rake
rake build
cp ../../pkg/grpc-1.15.0.gem $CURDIR/
```
_**Note:**_
        _`rake` command will fail during test execution, this is ok as there are some known issues for s390x in UPB repository, but ensure that RuboCop run successfully with `63 files inspected, no offenses detected` as output._


## 4) Build gitaly-proto gem

#### 4.1) Clone gitaly-proto source
```bash
cd $CURDIR
git clone https://gitlab.com/gitlab-org/gitaly-proto.git
cd gitaly-proto/
git checkout v1.5.0
mkdir -p _build/protoc/bin
cp /usr/bin/protoc _build/protoc/bin
```

#### 4.2) Update file `$CURDIR/gitaly-proto/Makefile` with the following contents:
```diff
@@ -11,7 +11,6 @@
 # Developer Tools
 PROTOC = $(TARGET_DIR)/protoc/bin/protoc
 PROTOC_GEN_GO = $(BIN_BUILD_DIR)/protoc-gen-go
-PROTOC_GEN_DOC = $(BIN_BUILD_DIR)/protoc-gen-doc
 
 .PHONY: all
 all: generate
@@ -43,13 +42,6 @@
 .PHONY: install-developer-tools
 install-developer-tools: $(TARGET_SETUP) $(PROTOC) .ruby-bundle
 
-.PHONY: docs
-docs: $(TARGET_SETUP) $(PROTOC_GEN_DOC) $(PROTOC)
-	rm -rf public && mkdir public
-	$(PROTOC) --doc_out=./public \
-	          --plugin=protoc-gen-doc=$(PROTOC_GEN_DOC) \
-	          *.proto
-
 $(PROTOC): $(TARGET_SETUP)
 	_support/install-protoc
 
@@ -57,5 +49,3 @@
 	bundle install --gemfile=_support/Gemfile --binstubs=$(BIN_BUILD_DIR)
 	touch $@	
 
-$(PROTOC_GEN_DOC): $(TARGET_SETUP)
-	go get -v -u github.com/pseudomuto/protoc-gen-doc/cmd/...
```

#### 4.3) Update file `$CURDIR/gitaly-proto/_support/release` with the following contents:
```diff
@@ -9,53 +9,29 @@
 
 REMOTE_REGEX = %r{gitlab.com.gitlab-org/gitaly-proto.git}
 
-# Sanity check
-%w[
-  git@gitlab.com:gitlab-org/gitaly-proto.git
-  https://gitlab.com/gitlab-org/gitaly-proto.git
-  https://janedoe@gitlab.com/gitlab-org/gitaly-proto.git
-].each do |remote|
-  abort "regex check failed failed for #{remote.inspect}" unless REMOTE_REGEX.match(remote)
-end
 
 def main(version)
-  remote = capture!(%w[git remote get-url --push origin])
-  unless REMOTE_REGEX.match(remote)
-    abort "Git remote 'origin' must match #{REMOTE_REGEX}, got #{remote.inspect}"
-  end
 
   unless version =~ /^[0-9]/
     abort "Version string #{version.inspect} does not look like a semver (e.g. \"1.0.2\"). Aborting."
   end
 
   run!(%w[make generate])
-  puts 'Testing for changed files'
-  run!(%w[git diff --quiet --exit-code])
-  puts 'Testing for staged changes'
-  run!(%w[git diff --quiet --cached --exit-code])
   write_version_files(version)
   version_msg = "Version #{version}"
-  run!(%W[git commit -m #{version_msg}])
   tag_name = "v#{version}"
-  run!(%W[git tag -a -m #{version_msg} #{tag_name}])
-  run!(%W[git show --pretty #{tag_name}])
   run!(%W[gem build #{GEM_NAME}.gemspec])
   puts "Proceed to publish version #{version}? Enter 'Yes' to continue; Ctrl-C to abort"
   $stdout.flush
   abort unless $stdin.gets.chomp == 'Yes'
-
-  run!(%W[git push origin HEAD #{tag_name}])
-  run!(%W[gem push #{GEM_NAME}-#{version}.gem])
 end
 
 def write_version_files(version)
   version_file = 'VERSION'
   open(version_file, 'w') { |f| f.puts version }
-  run!(%W[git add #{version_file}])
 
   go_version_file = 'go/VERSION'
   open(go_version_file, 'w') { |f| f.puts version }
-  run!(%W[git add #{go_version_file}])
 
   version_rb_template = ERB.new <<EOT
 # This file was auto-generated by #{$0}
@@ -65,7 +41,6 @@
 EOT
   version_rb = File.join(RUBY_PREFIX, RUBY_VERSION_FILE)
   open(version_rb, 'w') { |f| f.write(version_rb_template.result) }
-  run!(%W[git add #{version_rb}])
 end
 
 def error(msg)

```
#### 4.4) Build gitaly-proto gem
```bash
cd $CURDIR/gitaly-proto/
make
```
_**Note:**_
        _make command will fail with error `Makefile:25: recipe for target 'generate' failed` due incompatible protoc binary. Ignore the error and continue forward_

```bash
cp /usr/bin/protoc _build/protoc/bin
mkdir -p /usr/local/lib/ruby/gems/2.5.0/gems/grpc-tools-1.0.1/bin/s390x-linux
cp _build/bin/grpc_tools_ruby_protoc_plugin /usr/local/lib/ruby/gems/2.5.0/gems/grpc-tools-1.0.1/bin/s390x-linux
cp _build/bin/protoc-gen-go /usr/local/lib/ruby/gems/2.5.0/gems/grpc-tools-1.0.1/bin/s390x-linux
cp $CURDIR/grpc/bins/opt/grpc_ruby_plugin /usr/local/lib/ruby/gems/2.5.0/gems/grpc-tools-1.0.1/bin/s390x-linux
cp /usr/bin/protoc /usr/local/lib/ruby/gems/2.5.0/gems/grpc-tools-1.0.1/bin/s390x-linux
cp -r /usr/local/lib/ruby/gems/2.5.0/gems/grpc-tools-1.0.1/bin/x86_64-linux/google /usr/local/lib/ruby/gems/2.5.0/gems/grpc-tools-1.0.1/bin/s390x-linux
make
make release version=1.5.0
cp gitaly-proto-1.5.0.gem $CURDIR/
```

## 5) Build Gitlab-CE
#### 5.1) Clone the source
```bash
cd /home/git/
sudo -u git -H git clone https://gitlab.com/gitlab-org/gitlab-ce.git -b 11-7-stable gitlab
```

#### 5.2) Configure Gitlab
```bash
# Go to GitLab installation folder
cd /home/git/gitlab
# Copy the example GitLab config
sudo -u git -H cp config/gitlab.yml.example config/gitlab.yml
```
* Update file `/home/git/gitlab/config/gitlab.yml` with the following contents to change port number to 8234
```diff
@@ -30,7 +30,7 @@
   gitlab:
     ## Web server settings (note: host is the FQDN, do not include http://)
     host: localhost
-    port: 80 # Set to 443 if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
+    port: 8234 # Set to 443 if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
     https: false # Set to true if using HTTPS, see installation.md#using-https for additional HTTPS configuration details
 
     # Uncomment this line below if your ssh host is different from HTTP/HTTPS one
@@ -666,7 +666,7 @@
   # CAUTION!
   # Use the default values unless you really know what you are doing
   git:
-    bin_path: /usr/bin/git
+    bin_path: /usr/local/bin/git
 
   ## Webpack settings
   # If enabled, this will tell rails to serve frontend assets from the webpack-dev-server running

```

```bash
# Copy the example secrets file
sudo -u git -H cp config/secrets.yml.example config/secrets.yml
sudo -u git -H chmod 0600 config/secrets.yml

# Make sure GitLab can write to the log/ and tmp/ directories
chown -R git log/
chown -R git tmp/
chmod -R u+rwX,go-w log/
chmod -R u+rwX tmp/

# Make sure GitLab can write to the tmp/pids/ and tmp/sockets/ directories
chmod -R u+rwX tmp/pids/
chmod -R u+rwX tmp/sockets/

# Create the public/uploads/ directory
sudo -u git -H mkdir public/uploads/

# Make sure only the GitLab user has access to the public/uploads/ directory
# now that files in public/uploads are served by gitlab-workhorse
chmod 0700 public/uploads

# Change the permissions of the directory where CI job traces are stored
chmod -R u+rwX builds/

# Change the permissions of the directory where CI artifacts are stored
chmod -R u+rwX shared/artifacts/

# Change the permissions of the directory where GitLab Pages are stored
chmod -R ug+rwX shared/pages/

# Copy the example Unicorn config
sudo -u git -H cp config/unicorn.rb.example config/unicorn.rb

# Find number of cores
nproc
# Enable cluster mode if you expect to have a high load instance
# Set the number of workers to at least the number of cores
# Ex. change amount of workers to 3 for 2GB RAM server
sudo -u git -H editor config/unicorn.rb

# Copy the example Rack attack config
sudo -u git -H cp config/initializers/rack_attack.rb.example config/initializers/rack_attack.rb

# Configure Git global settings for git user
# 'autocrlf' is needed for the web editor
sudo -u git -H git config --global core.autocrlf input

# Disable 'git gc --auto' because GitLab already runs 'git gc' when needed
sudo -u git -H git config --global gc.auto 0

# Enable packfile bitmaps
sudo -u git -H git config --global repack.writeBitmaps true

# Enable push options
sudo -u git -H git config --global receive.advertisePushOptions true

# Configure Redis connection settings
sudo -u git -H cp config/resque.yml.example config/resque.yml

```
#### 5.3) Configure GitLab DB Settings
```bash
sudo -u git cp config/database.yml.postgresql config/database.yml
# Update username/password in config/database.yml.
# You only need to adapt the production settings (first part).
# If you followed the database guide then please do as follows:
# Change 'secure password' with the value you have given to $password
# You can keep the double quotes around the password
sudo -u git -H editor config/database.yml

# Make config/database.yml readable to git only
sudo -u git -H chmod o-rwx config/database.yml
```
#### 5.5) Install gems

* Update file `/home/git/gitlab/Gemfile` with the following contents:
```diff
@@ -417,10 +417,10 @@
 end
 
 # Gitaly GRPC client
-gem 'gitaly-proto', '~> 1.5.0', require: 'gitaly'
-gem 'grpc', '~> 1.15.0'
+#gem 'gitaly-proto', '~> 1.5.0', require: 'gitaly'
+#gem 'grpc', '~> 1.15.0'
 
-gem 'google-protobuf', '~> 3.6'
+#gem 'google-protobuf', '~> 3.6'
 
 gem 'toml-rb', '~> 1.0.0', require: false
 
```

```bash
bundle install --no-deployment --without development test mysql aws kerberos
cp /usr/local/lib/ruby/gems/2.5.0/cache/* $CURDIR/GEMREPO/repo/gems/
cp $CURDIR/gitaly-proto-1.5.0.gem $CURDIR/GEMREPO/repo/gems/
cp $CURDIR/google-protobuf-3.6.1.gem $CURDIR/GEMREPO/repo/gems/
cp $CURDIR/grpc-1.15.0.gem $CURDIR/GEMREPO/repo/gems/
cd $CURDIR/GEMREPO/repo
gem generate_index
cd /home/git/gitlab
```

* Update file `/home/git/gitlab/Gemfile` with the following contents:
```diff
@@ -417,10 +417,10 @@
 end
 
 # Gitaly GRPC client
-#gem 'gitaly-proto', '~> 1.5.0', require: 'gitaly'
-#gem 'grpc', '~> 1.15.0'
+gem 'gitaly-proto', '~> 1.5.0', require: 'gitaly'
+gem 'grpc', '~> 1.15.0'
 
-#gem 'google-protobuf', '~> 3.6'
+gem 'google-protobuf', '~> 3.6'
 
 gem 'toml-rb', '~> 1.0.0', require: false

```

```bash
sed -i "s|https://rubygems.org|file:${CURDIR}/GEMREPO/repo|" /home/git/gitlab/Gemfile
bundle install --no-deployment --without development test mysql aws kerberos
sudo chown -R git:git /home/git/gitlab/.bundle
sudo chmod -R u+rwX /home/git/gitlab/.bundle
sudo -u git -H bundle install --no-deployment --without development test mysql aws kerberos
```
#### 5.6) Install GitLab Shell
```bash
sudo -u git -H bundle exec rake gitlab:shell:install REDIS_URL=unix:/var/run/redis/redis.sock RAILS_ENV=production SKIP_STORAGE_VALIDATION=true
```

#### 5.7) Install gitlab-workhorse
```bash
sudo -u git -H bundle exec rake "gitlab:workhorse:install[/home/git/gitlab-workhorse]" RAILS_ENV=production
```

#### 5.8) Install gitlab-pages
```bash
cd /home/git
sudo -u git -H git clone https://gitlab.com/gitlab-org/gitlab-pages.git
cd gitlab-pages
sudo -u git -H git checkout v$(</home/git/gitlab/GITLAB_PAGES_VERSION)
sudo -u git -H make
```

#### 5.9) Install Gitaly

* Fetch Gitaly source
```bash 
cd /home/git/gitlab
sudo -u git -H bundle exec rake "gitlab:gitaly:install[/home/git/gitaly,/home/git/repositories]" RAILS_ENV=production
```

_**Note:**_
        _above command will fail. Ignore and continue with following steps_

*  Update file `/home/git/gitlab/lib/tasks/gitlab/gitaly.rake` with the following contents:
```diff
@@ -13,7 +13,7 @@
 
       version = Gitlab::GitalyClient.expected_server_version
 
-      checkout_or_clone_version(version: version, repo: args.repo, target_dir: args.dir)
+#      checkout_or_clone_version(version: version, repo: args.repo, target_dir: args.dir)
 
       command = %w[/usr/bin/env -u RUBYOPT -u BUNDLE_GEMFILE]
 
```

* Update file `/home/git/gitaly/_build/src/gitlab.com/gitlab-org/gitaly/ruby/Gemfile` with the following contents:
```diff
@@ -6,12 +6,12 @@
 gem 'rugged', '~> 0.27'
 gem 'github-linguist', '~> 6.1', require: 'linguist'
 gem 'gitlab-markup', '~> 1.6.5'
-gem 'gitaly-proto', '~> 1.3.0'
+#gem 'gitaly-proto', '~> 1.5.0'
 gem 'activesupport', '~> 5.0.2'
 gem 'rdoc', '~> 4.2'
 gem 'gitlab-gollum-lib', '~> 4.2', require: false
 gem 'gitlab-gollum-rugged_adapter', '~> 0.4.4', require: false
-gem 'grpc', '~> 1.15.0'
+#gem 'grpc', '~> 1.15.0'
 gem 'sentry-raven', '~> 2.7.2', require: false
 gem 'faraday', '~> 0.12'
 
@@ -19,7 +19,7 @@
 # This version needs to be in sync with GitLab CE/EE
 gem 'licensee', '~> 8.9.0'
 
-gem 'google-protobuf', '~> 3.6'
+#gem 'google-protobuf', '~> 3.6'
 
 group :development, :test do
   gem 'rubocop', '~> 0.50', require: false

```

* Update file `/home/git/gitaly/_build/src/gitlab.com/gitlab-org/gitaly/ruby/Gemfile.lock` with the following contents:
```diff
@@ -30,9 +30,9 @@
       multipart-post (>= 1.2, < 3)
     gemojione (3.3.0)
       json
-    gitaly-proto (1.3.0)
+    gitaly-proto (1.5.0)
       grpc (~> 1.0)
-    github-linguist (6.2.0)
+    github-linguist (6.1)
       charlock_holmes (~> 0.7.6)
       escape_utils (~> 1.2.0)
       mime-types (>= 1.19)

```



* Build local repository
```bash
cd /home/git/gitaly/_build/src/gitlab.com/gitlab-org/gitaly/ruby
cp /home/git/gitaly/ruby/vendor/bundle/ruby/2.5.0/cache/* $CURDIR/GEMREPO/repo/gems/
bundle install --no-deployment
cp /usr/local/lib/ruby/gems/2.5.0/cache/* $CURDIR/GEMREPO/repo/gems/
cp $CURDIR/gitaly-proto-1.5.0.gem $CURDIR/GEMREPO/repo/gems/
cp $CURDIR/google-protobuf-3.6.1.gem $CURDIR/GEMREPO/repo/gems/
cp $CURDIR/grpc-1.15.0.gem $CURDIR/GEMREPO/repo/gems/
cd $CURDIR/GEMREPO/repo
gem generate_index
```

* Update file `/home/git/gitaly/_build/src/gitlab.com/gitlab-org/gitaly/ruby/Gemfile` with the following contents:
```diff
@@ -7,12 +7,12 @@
 gem 'rugged', '~> 0.27'
 gem 'github-linguist', '~> 6.1', require: 'linguist'
 gem 'gitlab-markup', '~> 1.6.5'
-#gem 'gitaly-proto', '~> 1.5.0'
+gem 'gitaly-proto', '~> 1.5.0'
 gem 'activesupport', '~> 5.0.2'
 gem 'rdoc', '~> 4.2'
 gem 'gitlab-gollum-lib', '~> 4.2', require: false
 gem 'gitlab-gollum-rugged_adapter', '~> 0.4.4', require: false
-#gem 'grpc', '~> 1.15.0'
+gem 'grpc', '~> 1.15.0'
 gem 'sentry-raven', '~> 2.7.2', require: false
 gem 'faraday', '~> 0.12'
 
@@ -20,7 +20,7 @@
 # This version needs to be in sync with GitLab CE/EE
 gem 'licensee', '~> 8.9.0'
 
-#gem 'google-protobuf', '~> 3.6'
+gem 'google-protobuf', '~> 3.6'
 
 group :development, :test do
   gem 'rubocop', '~> 0.50', require: false

```

* Update file `/home/git/gitaly/_build/Makefile` with the following contents:
```diff
@@ -9,7 +9,7 @@
 # These variables may be overriden at runtime by top-level make
 PREFIX ?= /usr/local
 INSTALL_DEST_DIR := $(DESTDIR)$(PREFIX)/bin/
-BUNDLE_FLAGS ?= --deployment
+BUNDLE_FLAGS ?= --no-deployment
 ASSEMBLY_ROOT ?= /home/git/gitaly/_build/assembly
 
 unexport GOROOT

```

* Update file `/home/git/gitaly/_support/makegen.go` with the following contents:
```diff
@@ -225,7 +225,7 @@
 # These variables may be overriden at runtime by top-level make
 PREFIX ?= /usr/local
 INSTALL_DEST_DIR := $(DESTDIR)$(PREFIX)/bin/
-BUNDLE_FLAGS ?= --deployment
+BUNDLE_FLAGS ?= --no-deployment
 ASSEMBLY_ROOT ?= {{ .BuildDir }}/assembly
 
 unexport GOROOT

```

* Install Gitaly

```bash
cd /home/git/gitaly/
go build -o _build/makegen _support/makegen.go
cd /home/git/gitaly/_build/src/gitlab.com/gitlab-org/gitaly/ruby
sed -i "s|https://rubygems.org|file:${CURDIR}/GEMREPO/repo|" Gemfile
bundle install --no-deployment
cd /home/git/gitlab
sudo -u git -H bundle exec rake "gitlab:gitaly:install[/home/git/gitaly,/home/git/repositories]" RAILS_ENV=production
chmod 0700 /home/git/gitlab/tmp/sockets/private
chown git /home/git/gitlab/tmp/sockets/private
```

#### 5.10) Initialize Database and Activate Advanced Features

* Update file `/home/git/gitlab/lib/tasks/gitlab/setup.rake` with the following contents:
```diff
@@ -1,7 +1,6 @@
 namespace :gitlab do
   desc "GitLab | Setup production application"
   task setup: :gitlab_environment do
-    check_gitaly_connection
     setup_db
   end
 
```
```bash
sudo -u git -H bundle exec rake gitlab:setup RAILS_ENV=production
```

* Install Init Script
```bash
cd /home/git/gitlab
cp lib/support/init.d/gitlab /etc/init.d/gitlab
#Make GitLab start on boot:
sudo update-rc.d gitlab defaults 21
#Set up Logrotate
cp lib/support/logrotate/gitlab /etc/logrotate.d/gitlab
```

## 6) Verify Installation

* Check Application Status
```bash
#Check Application Status
sudo -u git -H bundle exec rake gitlab:env:info RAILS_ENV=production
#Compile GetText PO files
sudo -u git -H bundle exec rake gettext:compile RAILS_ENV=production
#Compile Assets
sudo -u git -H /usr/local/yarn-v1.13.0/bin/yarn install --production --pure-lockfile
sudo -E PATH=$PATH -u git -H bundle exec rake gitlab:assets:compile RAILS_ENV=production NODE_ENV=production
```
* Start Gitlab Instance
```bash
service gitlab start
```
* Set up Nginx server
```bash
cp lib/support/nginx/gitlab /etc/nginx/sites-available/gitlab
ln -s /etc/nginx/sites-available/gitlab /etc/nginx/sites-enabled/gitlab
# Edit 'listen 0.0.0.0:8234 default_server;' and 'listen [::]:8234 default_server;
editor /etc/nginx/sites-available/gitlab 
nginx -t
sudo service nginx restart
```
* Verify the installation
```bash
sudo -u git -H bundle exec rake gitlab:check RAILS_ENV=production
```
#### References: 
https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/install/installation.md