## Application Developer

### Prerequisites (to be simplified by including binaries):

 - Install [Python](https://www.python.org/downloads/windows/), v2.7.3 is recommended. It was also tested on v2.6. It doesn't work on v3.
 - [Node v0-12-0](http://blog.nodejs.org/2015/02/06/node-v0-12-0-stable/). Install it using the msi file. This will also install npm. Restart the system.

### Build

	npm install qminer

For debug version execute `npm install qminer --debug`

### Test

	npm install mocha -g
	cd node_module\qminer\test\nodejs
	mocha *.js

## QMiner Developer

### Prerequisites:

 - Install [Python](https://www.python.org/downloads/windows/), v2.7.3 is recommended. It was also tested on v2.6. It doesn't work on v3.
 - [Node v0-12-0](http://blog.nodejs.org/2015/02/06/node-v0-12-0-stable/). Install it using the msi file. This will also install npm. Restart the system.

 - Visual studio 2013

### Build

From git bash:

	git clone https://github.com/qminer/qminer.git
	cd qminer
	npm install

For debug version execute `npm install --debug`

### Test

	npm install mocha -g
	cd test\nodejs
	mocha *.js

## Troubleshooting

### Check prerequisites 

Check if your prerequisites are met. Open a command line and execute the following commands:

	python --version

The output should be something like: `Python 2.7.3`. If the version is higher, example 3.4.2, the installation will fail. If python is installed but not found, append the path to python.exe in the path variable (system environmental variables).

	node --version
	
The output should be: `v0.12.0`. If it fails, try reinstalling node and restarting.
	
	npm --version
	
The output should be similar to: `2.5.1`. If it fails, try reinstalling node and restarting.	

### Python

If the installation fails and the errors are related to python, you can specify the path to python, for example (developer installation instructions):

	npm install --python="c:\Python27\python.exe"
	npm install --python="c:\Python27\python.exe" --debug
