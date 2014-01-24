QMiner functionality is accessible through a JavaScript API. The JavaScript environment is in some ways similar to Node.js, but omits any functionality not necessary for QMiner's core tasks. The API includes a simple HTTP srever with RESTful web-service support for defining application specific web-service APIs.

The JavaScript API is implemented using [V8 JavaScript Engine](https://code.google.com/p/v8/), which lives in the same process as core QMiner objects. This allows for fast manipulation of QMiner objects, since data is moved from C++ to JavaScript and back only when needed.

JavaScript API requires [initialized work environment](Introduction).

## API Documentation

The documentation is organized in the following sections:
- [Libraries](#libraries)
- [Core QMiner objects](#core-qminer-objects)
- Stream aggregates
- Feature extraction
- Machine learning
- HTTP server and client
- File system
- System (console, process)

## Libraries

Scripts can load external libraries using `import` keyword, similar to C `include` keyword, followed by the name of the library to import. The library is imported by replacing the `import` statement with the the code from the imported library using a preprocessor.

Libraries are loaded from two places. The first is project's library folder (`src/lib/`) and the second is QMiner library folder (`QMINER_HOME/lib/`). Project's library folder has priority in case the library with the same name exists in both places.

The QMiner system comes with the following libraries (their functionality is assumed imported in the following sections):
- `util.js` -- adds several improvements to `qm`, `http` and other objects.
- `test.js` -- support for writing unit tests

Example:
```JavaScript
import "util.js"
```

> There is a plan underway to replace `import` with `require` in an implementation similar to Node.js

## Core QMiner objects

### QMiner 

QMiner (`qm`) is the core object in the API and is available in any script.

**Properties**:
- `a = qm.args` -- array of command-line arguments used to start current QMiner instance (TODO: move it to `process` object)

**Functions**:
- `s = qm.store(storeName)` -- store with name `storeName`; `null` when no such store
- `a = qm.getStoreList()` -- an array listing all existing stores
- `qm.createStore(storeDef)` -- create new store(s) based on given [definition](Store Definition)
- `qm.load.jsonFile(store, fileName)` -- load file `fileName` line by line, parsing each line as JSON and adding it as record to `store`
- `rs = qm.search(query)` -- execute `query` specified in [QMiner Query Language](Query Language) and returns a record set `rs` with results
- `qm.gc()` -- start garbage collection to remove records outside time windows

**Examples**:

```JavaScript
TODO
```

### Store

Store holds records. Each record has a unique 64-bit ID. Record ID can be used to directly access the record from the store using index operator:
```JavaScript
var store = qm.store("storeName");
var record = store[1234];
```

**Properties**:
- `store.name` -- name of the store
- `store.empty` -- `true` when store is empty
- `store.length` -- number of records in the store
- `rs = store.recs` -- create a record set containing all the records from the store
- `store.fields` -- array of all the field names
- `store.joins` -- array of all the join names
- `store.keys` -- array of all the [index keys](#index-key)

**Functions**:
- `store.add(record)` -- add `record` to the store 
- `store.addTrigger(trigger)` -- add `trigger` to the store triggers
- `r = store[recordId]` -- get record with ID `recordId`; returns `null` when no such record exists
- `r = store.rec(recordName)` -- get record named `recordName`; returns `null` when no such record exists
- `rs = store.sample(sampleSize)` -- create a record set containing a random sample of `sampleSize` records
- `key = store.key(keyName)` -- get [index key](#index-key) named `keyName`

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
  onAdd : function (person) { console.say("New record: " + person.Name); },
  onUpdate : function (person) { console.say("Updated record: " + person.Name); },
  onDelete : function (person) { console.say("Deleted record: " + person.Name); }
});

// iterating over records
var rs = qm.store("People");
for (var i = 0; i < rs.length; i++) {
  var rec = rs[i];
  console.say(rec.Name + " (" + rec.Gender + ")");
}
```

### Record set

### Record

### Trigger

### Index Key

## Stream Aggregates

Stream Aggregate:
 - type - aggregate type
 - name - aggregate name

Time Stream Aggregate
 - store - store name (implicit when called on a store in JavaScript API)
 - timeField - time field name
 - window 
   - object: { $value:123, $unit:second }
     - units: second, minute, hour, day
     - number of miliseconds

Time Num Stream Aggregate (+ Time Stream Aggregate)
 - field - numeric field name

Time Item Stream Aggregate (+ Time Stream Aggregate)
 - join - json describing one or more joins (if null, no join)
 - field - item field name

Count Aggregate (+ Time Stream Aggregate)

Numeric Aggregate (+ Time Num Stream Aggregate)

Numeric Groupped Aggregate (+ Time Num Stream Aggregate)
 - groupJoin - json describing one or more joinst to get to the grouping store
 - groupField - field around which numeric aggregates should be computed, if missing record name or ID is used

### Feature Extractors

Feature extractor:
 - type -- which implementation to use [random, numeric, categorical, multinomial, text, join, pair]
 - source: -- from where are input records 
    * string - store name
    * object
       - store - start store name
       - join - join name, join object or join array parsed by TJoinSeq -- not obligatory

Random:
 - seed -- random seed, default 0

Numeric:
 - normalize -- normalize values between 0.0 and 1.0, default is true
 - field -- name of the field from which to take the value

Categorical:
 - field -- name of the field from which to take the value

Multinomial:
 - field -- name of the field from which to take the value

BagOfWords:
 - field -- name of the field from which to take the value
 - stopwords -- default is english
   * string -- pre-defined stopword list [en, si, es, de]
   * array -- array of stopwords
   * object
      - language -- pre-defined stopword list language 
      - words -- array of stopwords
 - stemmer -- default is no stemmer
   * bool -- true to use porter stemmer
   * object
      - type -- which stemmer to use [porter, none]
      - realWord -- true to use real word surrfice forms and not stemms

Join:
 - bucketSize -- size of bucket in which we group consecutive records, default is 1

Pair:
 - first -- JSon defining first feature extractor
 - second -- JSon defining second feature extractor

var ftrSpace = qm.newFeatureSpace([ 
  { $type: 'text', source: { store: 'Movies' }, field: 'Title' },
  { $type: 'text', source: { store: 'Movies' }, field: 'Plot' },
  { $type: 'join', source: { store: 'Movies' }, join: 'Actor' },
  { $type: 'join', source: { store: 'Movies' }, join: 'Director' },
  { $type: 'numeric', source: { store: 'Movies' }, field: 'Rating', normalize: true }
]);

### Analytics

feature space
 - fs = qm.analytics.newFeatureSpace([... feature extractor JSon definitions ...])
 - fs.updateRecord(record)
 - fs.updateRecords(record set)
 - fs.finishUpdate()

svm
 - model = qm.analytics.trainSvmClassifier(ftrSpace, positive record set, negative record set, {c:1.0, j:1.0})
   - parameters
     - c - svm cost parameter (default is 1.0)
     - j - factor to multiply svm cost parameter for postiive examples with (default is 1.0)
     - normalize - should vectors be normalized to 1 (default is true)
 - bool res = model.classify(record) -- returns SVM score for a record
 - fs = model.featureSpace -- returnrs feature space used by SVM model

kmeans
 - [record sets] = qm.analytics.trainKMeans(ftrSpace, record set, {k: 10, maxIterations: 10, randomSeed: 1})
   - parameters:
     - k - number of clusters
     - maxIterations - max. number of iterations, stops sooner if convergence
     - randomSeed - 
