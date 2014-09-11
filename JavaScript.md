
QMiner functionality is accessible through a JavaScript API. The JavaScript environment
is similar to Node.js, but omits any functionality not necessary for QMiner's core tasks.
The API includes a simple HTTP server with RESTful web-service support for defining
application specific web-service APIs.

The JavaScript API is implemented using [V8 JavaScript Engine](https://code.google.com/p/v8/),
which lives in the same process as core QMiner objects. This allows for fast manipulation
of QMiner objects, since data is moved from C++ to JavaScript and back only when needed.
Currently, version 3.18 of V8 is used.

**Intellisense**: When using Visual Studio 2013 one can enable intellisense for the JavaScript API globally by navigating: 
Tools / Options / Text Editor / JavaScript / IntelliSense / References, and selecting "Implicit(Web)" reference group and adding qminer.intellisense.js and qminer.js (located in QMINER_HOME/src/qminer/)

JavaScript API requires [initialized work environment](Quick-Start).

## Table of contents

- [Libraries](#libraries)
- [Core QMiner objects](#core-qminer-objects)
 - [QMiner](#qminer)
 - [Stream Aggregate](#stream-aggregate)
 - [Store](#store)
 - [Store iterator](#store-iterator)
 - [Record set](#record-set)
 - [Record](#record)
 - [Index key](#index-key)
- [Linear Algebra](#linear-algebra)
 - [Vector](#vector)
 - [Matrix (dense matrix)](#matrix-dense-matrix)
 - [SpVector (sparse vector)](#spvector-sparse-vector)
 - [SpMatrix (sparse column matrix)](#spmatrix-sparse-column-matrix)
- [analytics.js (use require)](#analyticsjs-use-require)
 - [Feature Space](#feature-space)
 - [Support Vector Machine model](#support-vector-machine-model)
 - [Neural network model](#neural-network-model)
 - [Recursive Linear Regression model](#recursive-linear-regression-model)
 - [Hoeffding Tree model](#hoeffding-tree-model)
- [System and I/O](#system-and-io)
 - [Process](#process)
 - [utilities.js (use require)](#utilitiesjs-use-require)
 - [assert.js (use require)](#assertjs-use-require)
 - [Console](#console)
 - [File system](#file-system)
 - [Input File Stream](#input-file-stream)
 - [Output File Stream](#output-file-stream)
 - [HTTP](#http)
 - [HTTP Response](#http-response)
 - [Date-Time](#date-time)
- [Other libraries](#other-libraries)
 - [twitter.js (use require)](#twitterjs-use-require)
  
## Libraries

Scripts can load external libraries or modules in the same way as Node.js.

Library is loaded using `require` function:
```JavaScript
var test = require('testModule.js');
```

Modules export functionality by defining properties or functions on the `exports` object, 
for example (taken from Node.js documentation):
```JavaScript
var PI = Math.PI;
exports.area = function (r) {
  return PI * r * r;
};
exports.circumference = function (r) {
  return 2 * PI * r;
};
```

Libraries are loaded from two places. The first is project's library folder (`src/lib/`) 
and the second is QMiner library folder (`QMINER_HOME/lib/`). Project's library folder 
has priority in case the library with the same name exists in both places. Some libraries 
are implemented in C++, for example `analytics` and `time`.

The QMiner system comes with the following libraries:
- **analytics.js** -- main API for analytics techniques
- **utilities.js** -- useful JavaScript utilities, e.g., checking variable type
- **time** -- wrapper around user-friendly date-time object
- **assert.js** -- support for writing unit tests
- **twitter.js** -- support for processing tweets

## Core QMiner objects

### QMiner

QMiner (`qm`) is the core object in the API and is available in any script.

**Functions and properties:**

- `store = qm.store(storeName)` -- store with name `storeName`; `store = null` when no such store
- `strArr = qm.getStoreList()` -- an array of strings listing all existing stores
- `qm.createStore(storeDef)` -- create new store(s) based on given `storeDef` (Json) [definition](Store Definition)
- `qm.createStore(storeDef, storeSizeInMB)` -- create new store(s) based on given `storeDef` (Json) [definition](Store Definition)
- `rs = qm.search(query)` -- execute `query` (Json) specified in [QMiner Query Language](Query Language) 
  and returns a record set `rs` with results
- `qm.gc()` -- start garbage collection to remove records outside time windows
- `sa = qm.newStreamAggr(paramJSON)` -- create a new [Stream Aggregate](Stream-Aggregates) object `sa`. The constructor parameters are stored in `paramJSON` object. `paramJSON` must contain field `type` which defines the type of the aggregate.
- `sa = qm.newStreamAggr(paramJSON, storeName)` -- create a new [Stream Aggregate](Stream-Aggregates) object `sa`. The constructor parameters are stored in `paramJSON` object. `paramJSON` must contain field `type` which defines the type of the aggregate. Second parameter `storeName` is used to register the stream aggregate for events on the appropriate store.
- `sa = qm.newStreamAggr(paramJSON, storeNameArr)` -- create a new [Stream Aggregate](Stream-Aggregates) object `sa`. The constructor parameters are stored in `paramJSON` object. `paramJSON` must contain field `type` which defines the type of the aggregate. Second parameter `storeNameArr` is an array of store names, where the stream aggregate will be registered.
- `sa = qm.newStreamAggr(funObj)` -- create a new [Stream Aggregate](Stream-Aggregates). The function object `funObj` defines the aggregate name and four callbacks: onAdd (takes record as input), onUpdate (takes record as input), onDelete (takes record as input) and saveJson (takes one numeric parameter - limit) callbacks. An example: `funObj = new function () {this.name = 'aggr1'; this.onAdd = function (rec) { }; this.onUpdate = function (rec) { }; this.onDelete = function (rec) { };  this.saveJson = function (limit) { return {}; } }`.
- `sa = qm.newStreamAggr(funObj, storeName)` -- create a new [Stream Aggregate](Stream-Aggregates). The function object `funObj` defines the aggregate name and four callbacks: onAdd (takes record as input), onUpdate (takes record as input), onDelete (takes record as input) and saveJson (takes one numeric parameter - limit) callbacks. An example: `funObj = new function () {this.name = 'aggr1'; this.onAdd = function (rec) { }; this.onUpdate = function (rec) { }; this.onDelete = function (rec) { };  this.saveJson = function (limit) { return {}; } }`.  Second parameter `storeName` is used to register the stream aggregate for events on the appropriate store.
- `sa = qm.newStreamAggr(funObj, storeNameArr)` -- create a new [Stream Aggregate](Stream-Aggregates). The function object `funObj` defines the aggregate name and four callbacks: onAdd (takes record as input), onUpdate (takes record as input), onDelete (takes record as input) and saveJson (takes one numeric parameter - limit) callbacks. An example: `funObj = new function () {this.name = 'aggr1'; this.onAdd = function (rec) { }; this.onUpdate = function (rec) { }; this.onDelete = function (rec) { };  this.saveJson = function (limit) { return {}; } }`.  Second parameter `storeNameArr` is an array of store names, where the stream aggregate will be registered.
- `sa = qm.newStreamAggr(ftrExtObj)` -- create a new [Stream Aggregate](Stream-Aggregates). The `ftrExtObj = {type : 'ftrext', name : 'aggr1', featureSpace: fsp }` object has three parameters: `type='ftrext'`,`name` (string) and feature space `featureSpace` whose value is a feature space object.
- `sa = qm.newStreamAggr(ftrExtObj, storeName)` -- create a new [Stream Aggregate](Stream-Aggregates). The `ftrExtObj = {type : 'ftrext', name : 'aggr1', featureSpace: fsp }` object has three parameters: `type='ftrext'`,`name` (string) and feature space `featureSpace` whose value is a feature space object.  Second parameter `storeName` is used to register the stream aggregate for events on the appropriate store.
- `sa = qm.newStreamAggr(ftrExtObj, storeNameArr)` -- create a new [Stream Aggregate](Stream-Aggregates). The `ftrExtObj = {type : 'ftrext', name : 'aggr1', featureSpace: fsp }` object has three parameters: `type='ftrext'`,`name` (string) and feature space `featureSpace` whose value is a feature space object.  Second parameter `storeNameArr` is an array of store names, where the stream aggregate will be registered.
- `sa = qm.getStreamAggr(saName)` -- gets the stream aggregate `sa` given name (string).
- `strArr = qm.getStreamAggrNames()` -- gets the stream aggregate names of stream aggregates in the default stream aggregate base.
- `num = qm.load.jsonFileLimit(store, fileName, limit)` -- load file `fileName` 
  line by line, parsing each line as JSON and adding it as record to `store`.
  When `limit != -1` only first first `limit` lines are loaded. Returns `num`:
  the number of lines loaded.
- `num = qm.load.jsonFile(store, fileName)` -- load file `fileName` line by line, 
  parsing each line as JSON and adding it as record to `store`. Returns `num`:
  the number of lines loaded.
- `qm.printStreamAggr(store)` -- prints all current field values of every stream aggregate attached to the store `store`
- `qm.getAllStreamAggrVals(store)` -- returns a JSON where keys are stream aggregate names and values are their corresponding JSON values
- `global` -- holds the global scope (global `this`)
- `out_fun = curryScope(in_fun, scope, a1, ..., an)` -- returns function fn(a1, ..., an, ...), which evaluates in the provided scope
- `out_fun = curry(in_fun, a1, ..., an)` -- returns function fn(a1, ..., an, ...), which evaluates in the global scope
- `dir()` -- prints all global variables
- `dir(obj, printVals, depth, width, prefix, showProto)` -- recursively prints all keys of object `obj` as well as the keys of `obj.__proto__` (if `showProto` is true, default is false). 
  Parameter `printVals` (boolean, default false) prints values if `true` and type if `false`. Depth of recursion is controlled by `depth` (integer, default 1), width is controlled by `width` (integer, default 50). Every line starts with string `prefix`.
- `printj(obj)` -- prints json (converts obj to json using toJSON if necessary)

### Stream Aggregate

Stream aggregates are objects used for processing data streams - their main functionality includes four functions: onAdd, onUpdate, onDelte process a record, and saveJson which returns a JSON object that describes the aggregate's state.

**Functions and properties:**

- `str = sa.name` -- returns the name (unique) of the stream aggregate
- `sa = sa.onAdd(rec)` -- executes onAdd function given an input record `rec` and returns self
- `sa = sa.onUpdate(rec)` -- executes onUpdate function given an input record `rec` and returns self
- `sa = sa.onDelete(rec)` -- executes onDelete function given an input record `rec` and returns self
- `objJSON = sa.saveJson(limit)` -- executes saveJson given an optional number parameter `limit`, whose meaning is specific to each type of stream aggregate
- `sa = sa.save(fout)` -- executes save function given output stream `fout` as input. returns self.
- `sa = sa.load(fin)` -- executes load function given input stream `fin` as input. returns self.
- `objJSON = sa.val` -- same as sa.saveJson(-1)
- `num = sa.getInt()` -- returns a number if sa implements the interface IInt
- `num = sa.getFlt()` -- returns a number if sa implements the interface IFlt
- `num = sa.getTm()` -- returns a number if sa implements the interface ITm. The result is a windows timestamp (number of milliseconds since 1601)
- `num = sa.getFltLen()` -- returns a number (internal vector length) if sa implements the interface IFltVec.
- `num = sa.getFltAt(idx)` -- returns a number (element at index) if sa implements the interface IFltVec.
- `vec = sa.getFltV()` -- returns a dense vector if sa implements the interface IFltVec.
- `num = sa.getTmLen()` -- returns a number (timestamp vector length) if sa implements the interface ITmVec.
- `num = sa.getTmAt(idx)` -- returns a number (windows timestamp at index) if sa implements the interface ITmVec.
- `vec = sa.getTmV()` -- returns a dense vector of windows timestamps if sa implements the interface ITmVec.
- `num = sa.getInFlt()` -- returns a number (input value arriving in the buffer) if sa implements the interface IFltTmIO.
- `num = sa.getInTm()` -- returns a number (windows timestamp arriving in the buffer) if sa implements the interface IFltTmIO.
- `vec = sa.getOutFltV()` -- returns a dense vector (values leaving the buffer) if sa implements the interface IFltTmIO.
- `vec = sa.getOutTmV()` -- returns a dense vector (windows timestamps leaving the bugger) if sa implements the interface IFltTmIO.
- `num = sa.getN()` -- returns a number of records in the input buffer if sa implements the interface IFltTmIO.

### Store

Store holds records. Each record has a unique 64-bit ID. Record ID can be used to directly
access the record from the store using index operator:
```JavaScript
var store = qm.store("storeName");
var record = store[1234];
```

**Functions and properties:**
    
- `str = store.name` -- name of the store
- `bool = store.empty` -- `bool = true` when store is empty
- `len = store.length` -- number of records in the store
- `rs = store.recs` -- create a record set containing all the records from the store
- `objArr = store.fields` -- array of all the field descriptor JSON objects
- `objArr = store.joins` -- array of all the join names
- `objArr = store.keys` -- array of all the [index keys](#index-key) objects    
- `rec = store.first` -- first record from the store
- `rec = store.last` -- last record from the store
- `iter = store.forwardIter` -- returns iterator for iterating over the store from start to end
- `iter = store.backwardIter` -- returns iterator for iterating over the store from end to start
- `rec = store[recId]` -- get record with ID `recId`; 
    returns `null` when no such record exists
- `rec = store.rec(recName)` -- get record named `recName`; 
    returns `null` when no such record exists
- `recId = store.add(rec)` -- add record `rec` to the store and return its ID `recId`
- `rec = store.newRec(recordJson)` -- creates new record `rec` by (JSON) value `recordJson` (not added to the store)
- `rs = store.newRecSet(idVec)` -- creates new record set from an integer vector record IDs `idVec` (type la.newIntVec);
- `rs = store.sample(sampleSize)` -- create a record set containing a random 
    sample of `sampleSize` records
- `field = store.field(fieldName)` -- get details of field named `fieldName`
- `key = store.key(keyName)` -- get [index key](#index-key) named `keyName`
- `store.addTrigger(trigger)` -- add `trigger` to the store triggers. Trigger is a JS object with three properties `onAdd`, `onUpdate`, `onDelete` whose values are callbacks
- `sa = store.getStreamAggr(saName)` -- returns a stream aggregate `sa` whose name is `saName`
- `strArr = store.getStreamAggrNames()` -- returns the names of all stream aggregators listening on the store as an array of strings `strArr`
- `objJSON = store.toJSON()` -- returns the store as a JSON
- `qm.storeProto` -- the prototype object for qminer store. Implemented in store.js, every store inherits from it.
- `sa = store.addStreamAggr(param)` -- creates a new stream aggregate `sa` and registers it to the store
- `store.each(callback)` -- call `callback` on each element of the store
- `arr = store.map(callback)` -- call `callback` on each element of the store and store result to `arr`
- `rs = store.head(num)` -- return record set with first `num` records
- `rs = store.tail(num)` -- return record set with last `num` records

**Examples**:

```JavaScript
// adding new record
qm.store("Movies").add({
  Title: "The Hobbit: An Unexpected Journey", 
  Year: 2012, 
  directedBy: {
    Name: "Peter Jackson",
    Gender: "Male"
  }
}

// adding a trigger
qm.store("People").addTrigger({
  onAdd : function (person) { console.log("New record: " + person.Name); },
  onUpdate : function (person) { console.log("Updated record: " + person.Name); },
  onDelete : function (person) { console.log("Deleted record: " + person.Name); }
});

// iterating over records
var rs = qm.store("People");
for (var i = 0; i < rs.length; i++) {
  var rec = rs[i];
  console.log(rec.Name + " (" + rec.Gender + ")");
}
```    

### Store iterator


**Functions and properties:**
  
- `store = iter.store` -- get the store
- `rec = iter.rec` -- get current record
- `bool = iter.next()` -- moves to the next record or returns false if no record left; must be called at least once before `iter.rec` is available

### Record set

Record set holds a subset of records from a store. Records are stored in a vector. 
It can also hold a vector of aggregates, which were computed over the records from 
the set.

**Functions and properties:**
  
- `storeName = rs.store` -- store of the records
- `len = rs.length` -- number of records in the set
- `bool = rs.empty` -- `bool = true` when record set is empty
- `bool =  rs.weighted` -- `bool = true` when records in the set are assigned weights
- `rec = rs[n]` -- return n-th record from the record set
- `rs2 = rs.clone()` -- creates new instance of record set
- `rs2 = rs.join(joinName)` -- executes a join `joinName` on the records in the set, result is another record set `rs2`.
- `rs2 = rs.join(joinName, sampleS