## Prerequisites

QMiner requires git, subversion (to checkout V8), G++ tool-chain and UUID library:
```bash
sudo apt-get update
sudo apt-get install git
sudo apt-get install subversion
sudo apt-get install build-essential
sudo apt-get install uuid-dev
```

Make sure you use g++ 4.7 (required by V8 3.18):
```bash
g++ --version
```

If your version is lower install GCC 4.7:
```bash
sudo apt-get install gcc-4.7 g++-4.7
```

If you get an error installing GCC 4.7 use the following procedure:
```bash
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install g++-4.7
```

If your version is 4.8 then run:
```bash
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.7 60 --slave /usr/bin/g++ g++ /usr/bin/g++-4.7
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.7 40 --slave /usr/bin/g++ g++ /usr/bin/g++-4.7
```

Run the following command and select version 4.7:
```bash
sudo update-alternatives --config gcc
```

## Build

Clone and build QMiner:
```bash
git clone https://github.com/qminer/qminer.git
cd qminer
make lib
make
```

Run tests to make sure build process succeeded:
```bash
cd test/javascript
./test.sh
```

## Running

QMiner requires the following environment variable
- `QMINER_HOME` that points to `$QMINER_DIR/build`
- `PATH` to include `$QMINER_HOME`

Example, assumes we are currently at the cloned repository:
```bash
CURRENT_PATH=`pwd`
export QMINER_HOME=$CURRENT_PATH/build/
export PATH=$CURRENT_PATH/build/:$PATH
```
