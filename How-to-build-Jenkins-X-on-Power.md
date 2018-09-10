# Building Jenkins-x on Power

### Prerequisites

*    git
*    curl
*    wget
*    make
*    tar
*    Go 1.9 or later   
*    dep

### Configuring Go
-- The jx's binary eCLI is built on your machine in your GO Path.
```shell
sudo su
wget https://storage.googleapis.com/golang/go1.10.1.linux-ppc64le.tar.gz
chmod ugo+r go1.10.1.linux-ppc64le.tar.gz
tar -C /usr/local -xzf go1.10.1.linux-ppc64le.tar.gz
export PATH=$PATH:/usr/local/go/bin
export GOPATH=/<source_root>/
```

### Dep Installation

```shell
curl https://raw.githubusercontent.com/golang/dep/master/install.sh | sh
```

### Fork the Repository
-- Begin at Github by forking jx, then clone your fork locally. Since jx is a Go package, it should be located at $GOPATH/src/github.com/jenkins-x/jx.
```shell
mkdir -p $GOPATH/src/github.com/jenkins-x
cd $GOPATH/src/github.com/jenkins-x
git clone git@github.com:<username>/jx.git
cd jx
```

### Build 
-- With the prerequisites installed and your fork of jx cloned, you can make changes to local jx source code.
* Run make to build the jx binaries:
```shell
make build
```   
### Testing
* To run the standard test suite:
```shell
make test
```   
* To run the standard test suite including slow running tests:
```shell
make test-slow
```   
* To run all tests including integration tests (NOTE These tests are not encapsulated): 
```shell
make test-slow-integration
```   
* To get a nice HTML report on the tests: 
```shell
make test-report-html
```   
_**Note:** There are few test case failures which are intermittent and may pass on multiple run._

### References:
  [JX Building Guide](https://github.com/jenkins-x/jx/blob/master/docs/contributing/hacking.md)  
