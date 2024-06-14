# Running the application locally

## Prerequisites (OSX)
You need to install the following dependencies. JDK version is important,
using latest version won't work.

```bash
# Install apache maveni as follows; Navigate to https://maven.apache.org/download.cgi
# Select a recent archive, the following is recommend/has been proven to work:
# https://dlcdn.apache.org/maven/maven-3/3.9.7/binaries/apache-maven-3.9.7-bin.tar.gz
# then...

cd $HOME
mkdir software && cd software
curl https://dlcdn.apache.org/maven/maven-3/3.9.7/binaries/apache-maven-3.9.7-bin.tar.gz --output apache-maven-3.9.7-bin.tar.gz
gunzip apache-maven-3.9.7-bin.tar.gz
tar -xvf apache-maven-3.9.7-bin.tar

# Set these environment variables
export TERM=xterm-color
export M2_HOME=$HOME/software/apache-maven-3.9.7
export M2=$M2_HOME/bin

# Use brew to install the right JDK
brew update
brew tap homebrew/cask --force
brew install --cask temurin@8

# Run by invoking the `quickstart` script:
./quickstart
```

Once it is running, point your browser at http://localhost:9001
Use CTRL-D to shut down the application.

There are two fake companies with a single report:

- The Testing Company 000000001 (1 report)
- Another company 000000002 (1 report)
