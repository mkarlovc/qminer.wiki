### Prerequisites

Python v2.7.3 is recommended. It was also tested on python 2.6. It doesn't work on python 3.

	sudo apt-get install python2.7

Git is required if you want to build node.js from source

	sudo apt-get install git

node.js v0.12.0	

	git clone --branch 'v0.12.0' https://github.com/joyent/node.git
	cd node
	./configure
	sudo make install

npm (Node Package Manager)

	sudo apt-get update
	sudo apt-get install npm
	sudo npm update
	sudo apt-get install uuid-dev

### qminer module

	sudo npm install qminer

### testing (using mocha)

Tests require mocha

	sudo npm install -g mocha

In module root folder of the qminer module (includes index.js, package.json,...)

	./test/nodejs/test.sh

### Alternate Installation

With this procedure there is no need to install Node.js in advance as Node.js is automatically downloaded into folder src/third_party. First make sure you are using g++ 4.7. Then follow the following procedure

	cd $QMINER_HOME
	./configure
	node-gyp --nodedir=src/third_party/node --verbose configure build