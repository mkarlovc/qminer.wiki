### Prerequisites

Python v2.7.3 is recommended. It was also tested on python 2.6. It doesn't work on python 3.

	sudo apt-get install python2.7

Git is required if you want to build node.js from source

	sudo apt-get install git

node.js v0.11.14	

	git clone --branch 'v0.11.14' https://github.com/joyent/node.git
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

### testing

Tests require mocha

	sudo npm install -g mocha

In module root folder of the qminer module (includes index.js, package.json,...)

	./test/nodejs/test.sh


Alternative way without npm:

	git clone https://github.com/qminer/qminer

To generate XCode project files, say:

	npm install node-gyp -g
	node-gyp configure --target=v0.11.14 -- -f xcode

Build module (append --debug for debug build)

	node-gyp build --target=v0.11.14
	
Install dependencies (check this)

	npm install -g mocha
	npm install bindings
	cd test/nodejs
	mocha *.js

### XCode project

To generate XCode project files, say:

	 node-gyp configure -- -f xcode