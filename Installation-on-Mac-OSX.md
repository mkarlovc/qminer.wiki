## Prerequisites

QMiner requires git and subversion (to checkout V8). The following instructions assume OS X Mavericks.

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
./mac_test.sh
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
