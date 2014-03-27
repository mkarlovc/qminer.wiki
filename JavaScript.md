QMiner functionality is accessible through a JavaScript API. The JavaScript environment is similar to Node.js, but omits any functionality not necessary for QMiner's core tasks. The API includes a simple HTTP server with RESTful web-service support for defining application specific web-service APIs.

The JavaScript API is implemented using [V8 JavaScript Engine](https://code.google.com/p/v8/), which lives in the same process as core QMiner objects. This allows for fast manipulation of QMiner objects, since data is moved from C++ to JavaScript and back only when needed. Currently, version 3.18 of V8 is used.

JavaScript API requires [initialized work environment](Introduction).

## API Documentation

The documentation is organized in the following sections:
- [Libraries](#libraries)
- [Core QMiner objects](#core-qminer-objects)
  - [QMiner](#qminer)
  - [Store](#store)
  - [Record set](#record-set)
  - [Record](#record)
  - [Trigger](#trigger)
  - [Index key](#index-key)
- [Aggregates](#aggregates)
- [Stream aggregates](#stream-aggregates)
- [Analytics](#analytics)
  - [Feature extraction](#feature-extraction)
  - [Machine learning](#machine-learning)
- HTTP server and client
- File system
- System (console, process)

## Libraries

Scripts can load external libraries or modules in the same way as Node.js.

Library is loaded using `require` function:
```JavaScript
var test = require('testModule.js');
```

Modules export functionality by defining properties or functions on the `exports` object, for example (taken from Node.js documentation):
```JavaScript
var PI = Math.PI;
exports.area = function (r) {
  return PI * r * r;
};
exports.circumference = function (r) {
  return 2 * PI * r;
};
```

Libraries are loaded from two places. The first is project's library folder (`src/lib/`) and the second is QMiner library folder (`QMINER_HOME/lib/`). Project's library folder has priority in case the library with the same name exists in both places. Some libraries are implemented in C++, for example `analytics` and `time`.

The QMiner system comes with the following libraries:
- `analytics` -- main API for analytics techniques
- `time` -- wrapper around user-friendly date-time object
- `assert.js` -- support for writing unit tests

## Core QMiner objects

### QMiner 

QMiner (`qm`) is the core object in the API and is available in any script.

**Properties**:

- `a = qm.args` -- array of command-line arguments used to start current QMiner instance (TODO: move it to `process` object)
- `qm.analytics` -- object containing analytics functions; details are in [Analytics](#analytics) section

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
- `store.addStreamAggr(TypeName, Parameters);` -- add new [stream aggregate](#stream-aggregates) of type `TypeName` to the store; stream aggregate is passed `Parameters` JSon in the constructor
- `sa = store.getStreamAggr(Name)` -- returns current value of stream aggregate `Name`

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

Record set holds a subset of records from a store. Records are stored in a vector. It can also hold a vector of [aggregates](#aggregates), which were computed over the records from the set.

**Properties**:

- `rs.store` -- store of the records
- `rs.empty` -- `true` when record set is empty
- `rs.length` -- number of records in the set
- `rs.weighted` -- true when records in the set are assigned weights

**Functions**:

- `crs = rs.clone()` -- creates new instance of record set
- `jrs = rs.join(JoinName)` -- executes a join `JoinName` on the records in the set, result is another record set
- `jrs = rs.join(JoinName, SampleSize)` -- executes a join `JoinName` on a sample of `SampleSize` records in the set, result is another record set
- `aggr = rs.aggr()` -- returns an array of all the [aggregates](#aggregates) contained in the records set
- `aggr = rs.aggr(Query)` -- creates a new [aggregate](#aggregates) based on the `Query` parameters
- `rs.trunc(Recs)` -- truncate to first `Recs` record
- `srs = rs.sample(Recs)` -- create new record set by randomly sampling `Recs` records
- `rs.shuffle(Seed)` -- shuffle order using random seed `Seed`
- `rs.reverse()` -- reverse record order
- `rs.sortById(Asc)` -- sort records according to record id; if `Asc > 0` sorted in ascending order
- `rs.sortByFq(Asc)` -- sort records according to weight; if `Asc > 0` sorted in ascending order
- `rs.sortByFq(FieldName, Asc)` -- sort records according to value of field `FieldName`; if `Asc > 0` sorted in ascending order
- `rs.sort(comparator)` -- sort records according to `comparator` callback
- `rs.filterById(minId, maxId)` -- keeps only records with ids between `minId` and `maxId`
- `rs.filterByFq(minFq, maxFq)` -- keeps only records with weight between `minFq` and `maxFq`
- `rs.filterByField(FieldName, minVal, maxVal)` -- keeps only records with numeric value of field `FieldName` between `minVal` and `maxVal`
- `rs.filterByField(FieldName, Val)` -- keeps only records with string value of field `FieldName` equal to `Val`
- `rs.filter(filter)` -- keeps only records that pass `filter` callback

**Examples**:

```JavaScript
TODO
```

### Record

**Properties**:

**Functions**:

**Examples**:

```JavaScript
TODO
```

### Trigger

### Index Key

## Aggregates

## Stream Aggregates

```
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

Time series tick [timeSeriesTick]
 - timestamp - field name providing time (must be datetime)
 - value - field name providing value (must be float)

Ema Aggregate [ema]
 - emaType - interpolation used in ema [previous, linear, next]
 - interval - time interval for definition of decay (milliseconds)
 - initWindow - time window of requiered values for initialization (milliseconds)
 - inAggr - input aggregate implementig time series interface (E.g. tick)

Resampler [resampler]
 - outStore - where to store resampled records
 - timestamp - field from input store providing time
 - fields - array of fields to be interpolated
   - name - name of the field (must be of type float)
   - interpolator - type of interpolator to use [previous]
 - createStore - true when outStore should be first created, default is false
 - start - time when the interpolation starts
 - interval - number of milliseconds between resampled records
```

## Analytics

### Feature Extractors

```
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
 - normalize -- normalize values between 0.0 and 1.0, default is false
 - min, max -- (optional) provide minimal and maximal value used form normalization
 - field -- name of the field from which to take the value

Categorical:
 - values -- (optional) fixed set of values, which form a fixed feature set, no dimensionality changes if new values are seen in the updates.
 - hashDimension -- (optional) hashing code to set fixed dimensionality, all values are hashed (TStr::GetPrimHashCd()) and divided modulo hashDimension to get corresponding dimension. 
 - field -- name of the field from which to take the value

Multinomial:
 - normalize -- normalize resulting vector of the extractor to have L2 norm 1.0, default is false
 - values -- (optional) fixed set of values, which form a fixed feature set, no dimensionality changes if new values are seen in the updates.
 - hashDimension -- (optional) hashing code to set fixed dimensionality, all values are hashed (TStr::GetPrimHashCd()) and divided modulo hashDimension to get corresponding dimension. 
 - datetime -- (optional) same as 'values', only with predefined values which are extracted from date and time (month, day of month, day of week, time of day, hour). This fixes the dimensionality of feature extractor at start, making it not change dimension as new dates are seen, default is false. Cannot be used same time as values.
 - field -- name of the field from which to take the value

BagOfWords:
 - normalize -- normalize resulting vector of the extractor to have L2 norm 1.0, default is true
 - weight -- type of weighting used for scoring terms. Options: none (1 if term occurs, 0 otherwise), tf (term frequency in the document), idf (inverse document frequency in the document), tfidf (default, product of tf and idf score)
 - hashDimension -- (optional) hashing code to set fixed dimensionality, all values are hashed (TStr::GetPrimHashCd()) and divided modulo hashDimension to get corresponding dimension. 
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
 - mode -- how are multi-record cases merde
   * string [ concatenate, centroid]
 - stream -- details on forgetting old IDFs when running on stream
   * field -- (optional) field name which is providing timestamp, if missing system time is used
   * factor -- forgetting factor, by which old IDFs are multiplied after each iteration
   * interval -- time between iterations when factor is applied, standard JSon time format is used to specify the interval duration (TODO: link describing TTm::GetMSecsFromJsonVal format)

Join:
 - bucketSize -- size of bucket in which we group consecutive records, default is 1

Pair:
 - first -- JSon defining first feature extractor
 - second -- JSon defining second feature extractor

var ftrSpace = qm.analytics.newFeatureSpace([ 
  { type: 'text', source: { store: 'Movies' }, field: 'Title' },
  { type: 'text', source: { store: 'Movies' }, field: 'Plot' },
  { type: 'join', source: { store: 'Movies' }, join: 'Actor' },
  { type: 'join', source: { store: 'Movies' }, join: 'Director' },
  { type: 'numeric', source: { store: 'Movies' }, field: 'Rating', normalize: true }
]);
```

### Machine Learning

```
feature space
 - fs = require('analytics').newFeatureSpace([... feature extractor JSon definitions ...])
 - fs.updateRecord(record)
 - fs.updateRecords(record set)
 - fs.finishUpdate()

svm
 - model = require('analytics').trainSvmClassifier(ftrSpace, positive record set, negative record set, {c:1.0, j:1.0})
   - parameters
     - c - svm cost parameter (default is 1.0)
     - j - factor to multiply svm cost parameter for postiive examples with (default is 1.0)
     - normalize - should vectors be normalized to 1 (default is true)
 - bool res = model.classify(record) -- returns SVM score for a record
 - fs = model.featureSpace -- returnrs feature space used by SVM model

kmeans
 - [record sets] = require('analytics').trainKMeans(ftrSpace, record set, {k: 10, maxIterations: 10, randomSeed: 1})
   - parameters:
     - k - number of clusters
     - maxIterations - max. number of iterations, stops sooner if convergence
     - randomSeed - 

recursive linear regression
 - model = require('analytics').recLogReg(...);
```

### Time object

Wrapper around TTm. Used as return for `DateTime` field type. New one can be created using `require('time')`.

Properties:
 - `tm.string` - string representation of time
 - `tm.timestamp` - unix timestamp representation of time (seconds since 1970)
 - `tm.now` - returns new time object representing current local time
 - `tm.nowUTC` - returns new time object represented current UTC time

Functions:
 - `tm.add(val, unit)` - adds `val` to the time; `unit` defines the unit of `val`, options are `second` (default), `minute`, `hour`, and `day`.
 - `tm.sub(val, unit)` - subtracts `val` from the time; `unit` defines the unit, same as in `add`
 - `tm.toJSON()` - returns json representation of time