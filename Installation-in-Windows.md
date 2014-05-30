## Prerequisites

QMiner requires git, subversion (to checkout V8), Visual Studio 2013, Visual Studio 2010:
- set up github
- check if svn is installed (svn.exe should run from command line, this is a feature that has to be checked when installing torotise svn)

## Build

- Clone qminer from: https://github.com/qminer/qminer
- Go to the qminer root folder
```bash
cd src/third_party
v8-checkout.bat 
v8-build.bat 
libuv-build.bat
```

- open qminer.sln in the qminer root folder (don't update VC++ compiler and libraries!) and build it

## Running
Edit USER environmental variables for your account, create a variable QMINER_HOME and set it to the path of your qminer/build folder. Create or edit PATH in user variables and add the path to qminer/build folder. (restart Visual Studio!)

Go to qminer root folder.
```bash
cd test/javascript
test.bat
```