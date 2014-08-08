Installation
------------

Follow the following procedure to clone, build and test QMiner build:

1. Clone to local repository
2. Checkout and build third party libraries (V8, libuv)
3. Build GLib and QMiner
4. Run tests

```bash
git clone https://github.com/qminer/qminer.git
cd qminer
make lib
make
./test/javascript/test.sh
```

For more detailed installation check the following instructions:
- [Linux installation](Installation-in-Linux)
- [Windows installation](Installation-in-Windows)

The result is located in the project build directory (`./build`), which contains the following files and directories:
 - *qm* - QMiner executable
 - gui/ - administration GUI
 - lib/ - available JavaScript libraries (can be included using 'require')
 - *UnicodeDef.Bin* - Unicode definitions file


Project structure
-----------------

By default, each QMiner project is assumed to have the following structure
 - db/ - directory in which QMiner data files are stored
 - src/ - directory containing JavaScript code of core files
 - src/lib/ - directory with project specific JavaScript libraries ('require')
 - sandbox/ - host for directories available to JavaScript libraries
 - www/ - if present, this directory is automatically mapped to http://localhost/www/
 - *qm.conf* - configuration file (QMiner creates one for you if nothing is there)


Command-line
------------

The following commands assume we have installed QMiner in QMINER_HOME folder. 
We are currently located in the folder in which we want to host the database.

Create directory structure and the basic qm.conf file:
 - `qm config` -- setup using default parameters (port=8080, cache=1024)
 - `qm config -port=8080 -cache=2048` -- setup using the specified port and cache size

Initialize empty database:
 - `qm create` -- creates generic base and initializes index
 - `qm create -def=schema.def` -- creates generic base and empty stores defined in `schema.def`. An example of how such .def file should look like can be found in the project directory under /test/javascript/movies.def. More information can be found on the [Store definition wiki](StoreDef).

Start QMiner engine:
 - `qm start` -- runs qminer engine using the `./qm.conf` configuration file
 - `qm start -conf=custom.conf` -- runs qminer engine using the custom configuration file `custom.conf`
 - `qm start -rdonly` -- runs qminer engine in read-only mode (default is update)
 - `qm start -noserver` -- runs qminer engine in without starting the web-server; stops after all scripts are executed.

Stop QMiner engine:
 - `qm stop` -- stops qminer engine started using `./qm.conf` configuration file
 - `qm stop -conf=custom.conf` -- stops qminer engine started using custom configuration file
 

JavaScript
----------

On start QMiner loads and executes all the scripts located in `./src/` folder and initializes the server. If the scripts assume any startup parameters, they can be passed to QMiner when starting using command-line parameters. For example: `qm start -cid=12345`. The parameters are available to all scripts using `qm.args` property.

The scripts can register custom web services using `http.onRequest('name', 'GET', function (req, res) { ... });`. Web services live in the namespace of individual scripts. In the above example, assuming the script was located in script.js, the web service would be located at `http://localhost:8080/script/name`. Request parameters and body are included in `req` object.

Once the engine starts, it creates a server listening on the specified port, default being 8080. It serves administration interface, located at `/admin/`, which can be used to define stores and create and edit scripts (under development).

For more details check the following resources:
+ [JavaScript API](JavaScript)
+ [Store definition](Store-definition)
+ [Query Language](Query-Language)
+ [Configuration](Configuration)
