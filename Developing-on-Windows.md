These instructions are for compiling, unit testing and debugging the C++ based node.js addon. If you only want to use the qminer module, you only need to follow the steps in README.md.

### Prerequisites

 - node.js v0.12.7 x64 (or any 64bit version v0.12.x): [https://nodejs.org/download/release/v0.12.7/x64/node-v0.12.7-x64.msi].
 - check the Windows requirements listed at: https://github.com/nodejs/node-gyp (you will need at least Python 2.7.3, Visual Studio 2013 (Express works fine), refer to the link for other possible requirements and troubleshooting)
 - git, if you will contribute

### Check prerequisites

Check if your prerequisites are met. Open a command line and execute the following commands:

	python --version

The output should be something like: `Python 2.7.3`. If it fails, try reinstalling python and restarting.

	node --version
	
The output should look like: `v0.12.7` (or any version v0.12.x). If it fails, try reinstalling node and restarting.
	
	npm --version
	
The output should be similar or higher: `2.5.1`. If it fails, try reinstalling node and restarting.	

### Build

First time install with git:

```
git clone https://github.com/qminer/qminer.git && cd qminer
npm install --build-from-source
```

First time without git:
```
npm install qminer/qminer --build-from-source
```

After the first build you can open the Visual Studio solution file **qminer\build\binding.sln** and build from IDE.

### Run unit tests (from qminer root folder)

	npm install -g mocha
	cd test\nodejs
	mocha *.js

### Debug C++ code executed when running scripts

Let's say our working directory is "C:\code". 
 - Download [https://nodejs.org/download/release/v0.12.7/node-v0.12.7.tar.gz]
and extract the archive to "C:\code". This will create the folder: "C:\code\node-0.12.7"
	
Build node:

	cd "C:\code\node-0.12.7"
	vcbuild release x64 nosign
	vcbuild debug x64 nosign

Now when you open the solution (binding.sln in qminer\build), first select Debug configuration. 
Then select action_after_build - properties - Debugging and set:
- Command: c:\code\node-0.12.7\build\Debug\node.exe
- Command Arguments: script.js
- Working Directory: path_to_script_folder

### Linear algebra:

TODO

