## Prerequisites:

 - Git
 - Python v2.7.3 is recommended. It was also tested on python 2.6. It doesn't work on python 3.
 - Node v0.12.0 (or any v0.12.x): [http://blog.nodejs.org/2015/02/06/node-v0-12-0-stable/]. On Windows install it using the msi file. This will also install npm. Restart the system.
 - Visual studio 2013
 - Node.JS source code: Download from [https://github.com/joyent/node/archive/v0.12.0.zip] and extract the archive. Let's refer to the source code folder as `NODE_ROOT` (example "C:\code\node-0.12.0"). Commands below build a release and a debug version of node.

## Using npm (Application developers)

### Check prerequisites

Check if your prerequisites are met. Open a command line and execute the following commands:

	python --version

The output should be something like: `Python 2.7.3`. If it fails, try reinstalling python and restarting.

	node --version
	
The output should be: `v0.12.0`. If it fails, try reinstalling node and restarting.
	
	npm --version
	
The output should be similar to: `2.5.1`. If it fails, try reinstalling node and restarting.	

### Build and test

Let's say our working directory is "C:\code". 
 - Download [https://github.com/joyent/node/archive/v0.12.0.zip]
and extract the archive to "C:\code". This will create the folder: "C:\code\node-0.12.0"

Build node:

	cd "C:\code\node-0.12.0"
	vcbuild release x64 nosign
	vcbuild debug x64 nosign


Install qminer:

	cd "C:\code"
	npm update
	npm install qminer --nodedir="C:\code\node-0.12.0"

Test:

	npm install -g mocha
	cd "c:\code\node_modules\qminer\test\nodejs"
	mocha *.js

## Using node-gyp (QMiner developers)

### Check prerequisites

Check if your prerequisites are met. Open a command line and execute the following commands:

	python --version

The output should be something like: `Python 2.7.3`. If the version is higher, example 3.4.2, the installation will fail. If python is installed but not found, append the path to python.exe in the path variable (system environmental variables).

	node --version
	
The output should be: `v0.12.0`. If it fails, try reinstalling node and restarting.
	
	npm --version
	
The output should be similar to: `2.5.1`. If it fails, try reinstalling node and restarting.	

Check that your node installation is 64-bit: open the node interpreter by typing "node" into the command prompt and type
	
	process.arch
	
The output should be 'x64'. If it is not, then uninstall node and reinstall the 64-bit version.


### Build and test

Let's say our working directory is "C:\code". 
 - Download [https://github.com/joyent/node/archive/v0.12.0.zip]
and extract the archive to "C:\code". This will create the folder: "C:\code\node-0.12.0"
	
Build node:

	cd "C:\code\node-0.12.0"
	vcbuild release x64 nosign
	vcbuild debug x64 nosign

Install git and execute the following using git bash (alternatively, use Tortoise Git to clone). 
 - Git clone https://github.com/qminer/qminer.git in "C:\code". This will create a folder "C:\code\qminer".

Execute:

	cd "C:\code\qminer"
	npm install node-gyp -g
	npm install bindings
	npm install sget
	node-gyp configure build --nodedir="C:\code\node-0.12.0"
	node-gyp configure build --nodedir="C:\code\node-0.12.0" --debug

Test

	npm install mocha -g
	cd "C:\code\qminer\test\nodejs"
	mocha *.js

### Troubleshooting

If node-gyp configure build commands fails and the errors are related to python, you can specify the path to python, for example:

	node-gyp configure build --nodedir="C:\code\node-0.12.0" --python="c:\Python27\python.exe"
	node-gyp configure build --nodedir="C:\code\node-0.12.0" --python="c:\Python27\python.exe" --debug
