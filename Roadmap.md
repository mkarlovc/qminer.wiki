Recently implemented stuff is crossed out.

## Features
- Tests
  - ~~Add function to `process` which can modify exit code without exiting QMiner~~
  - ~~Update `assert.js` to use exit code to indicate failure of tests~~
  - ~~Clean `test.sh` to just use qm directly, ignoring grep and other current hacks~~
- User interface:
  - Reusable D3 visualizations for common scenarios (time series, histograms, bar charts, maps, etc.)
  - Administrative interface for monitoring stores, resources, etc.
- TStore API
  - ~~Iterator going backwards~~
  - Sampling that does not start with record set GetAllRecSet() (works fast on big stores)
  - ~~Extend primary field to cover other types besides strings: int, uint64, float, time~~
  - Drop store, clear store
- JavaScript APIs:
  - Add methods to store:
    - ~~`store.first` -- returns record with lowest ID~~
    - ~~`store.head(n)` -- returns `n` records with lowest IDs~~
    - ~~`store.last` -- returns record with highest ID~~
    - ~~`store.tail(n)` -- returns `n` records with highest IDs~~
    - ~~`store.map(callback)` -- same as recordSet.map, implemented using store iterator~~
  - ~~Upgrade stream aggregate base and stream aggregates to full JavaScript objects~~
  - ~~Add ability to create new stream aggregates in JavaScript~~
  - Add select to record set (see notes below for details)
- Analytic layer
  - Expose tokenizer as object in JavaScript
  - Integrate SNAP as source of graph features
  - ~~Replace current SVM implementation with stochastic gradient descent which scales better~~
  - Classification and clustering using inverted index to speed-up and scale
  - Import stopwords from Solr
  - Integrate some NLP library for basic preprocessing (POS tagging, chunking, NER) 
- Data layer:
  - Make several TGixs, one for <int,uint64>, one for <uchar,uint64>, and potentially other combinations
  - Integrate index locality sensitive hashing index for sparse vectors
  - Integrate B-tree index for linearly ordered types (e.g. integers, dates)
  - Indexing using SNAP network structures
  - Joins which go over primary fields, and do not require any new structure
- Integration with other services
  - Support for calling [enrycher](http://enrycher.ijs.si/)
  - Support for simple pulling of data from Twitter, [Newsfeed](http://newsfeed.ijs.si), etc.
  - Integrate Text Garden crawler as data input
- SNAP integration
  - Basic Index:
    - Maintain a graph [directed/nondirected]:
      - Node = <store, record>
      - Edge = vector<record>, 
    - Operations:
      - Save/Load
      - Add(node1, node2, edge record)
      - Delete(node1, node2, edge record)
      - Find(node1) => {neighbor nodes}
      - Find(node1, nod2) => edge records
      - Indicators(node) => features of the node
      - Indicators() => features of the graph
    - Aggregates:
      - Batch aggregate (computed in batch on a given record set)
      - Stream aggregates (graph for a given time window)
      - Combination of several aggregates (differences)


## Deployment issues
- Linux: get rid of gcc 4.6 dependency (build it with the latest gcc)
- Windows: visual studio 2013: ~~PRLOQO problems (SVM)~~, v8, libuv
- Node.js: depend on Node.js only
- Node.js: compatibility with node.js modules (resolve the require and module compatibility issue)
- Editor for QMiner apps:
  - Cloud9: https://c9.io/
  - Their editor: http://en.wikipedia.org/wiki/Ace_(editor) / http://ace.ajax.org/


## RecordSet.select(...)

Get array of users above age 18: `SELECT * FROM Users WHERE Age > 18`
```
qm.search({
        $from: Users
        Age: {$gt: 18}
})
```

Get cities and ages of users above age 18: `SELECT City FROM Users WHERE Age > 18`
```
qm.search({
        $from: Users
        Age: {$gt: 18}
}).select([City, Age]);
```

Get cities from users above age 18: `SELECT DISTINCT City FROM Users WHERE Age > 18`
```
qm.search({
        $from: Users
        Age: {$gt: 18}
}).selectDistinct([City])
```
