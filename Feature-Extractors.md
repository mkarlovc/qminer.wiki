### Feature extractor
 - type -- which implementation to use [constant, random, numeric, categorical, multinomial, text, join, pair, jsfunc, dateWindow]
 - source: -- from where are input records 
    * string - store name
    * object
       - store - start store name
       - join - join name, join object or join array parsed by TJoinSeq -- not obligatory

### Constant
 - const -- constant num, default 1.0

### Random
 - seed -- random seed, default 0

### Numeric
 - normalize -- normalize values between 0.0 and 1.0, default is false
 - min, max -- (optional) provide minimal and maximal value used form normalization
 - field -- name of the field from which to take the value

### Categorical
 - values -- (optional) fixed set of values, which form a fixed feature set, no dimensionality changes if new values are seen in the updates.
 - hashDimension -- (optional) hashing code to set fixed dimensionality, all values are hashed (TStr::GetPrimHashCd()) and divided modulo hashDimension to get corresponding dimension. 
 - field -- name of the field from which to take the value

### Multinomial
 - normalize -- normalize resulting vector of the extractor to have L2 norm 1.0, default is false
 - values -- (optional) fixed set of values, which form a fixed feature set, no dimensionality changes if new values are seen in the updates.
 - hashDimension -- (optional) hashing code to set fixed dimensionality, all values are hashed (TStr::GetPrimHashCd()) and divided modulo hashDimension to get corresponding dimension. 
 - datetime -- (optional) same as 'values', only with predefined values which are extracted from date and time (month, day of month, day of week, time of day, hour). This fixes the dimensionality of feature extractor at start, making it not change dimension as new dates are seen, default is false. Cannot be used same time as values.
 - field -- name of the field from which to take the value

### BagOfWords
 - normalize -- normalize resulting vector of the extractor to have L2 norm 1.0, default is true
 - weight -- type of weighting used for scoring terms. Options: none (1 if term occurs, 0 otherwise), tf (term frequency in the document), idf (inverse document frequency in the document), tfidf (default, product of tf and idf score)
 - hashDimension -- (optional) hashing code to set fixed dimensionality, all values are hashed (TStr::GetPrimHashCd()) and divided modulo hashDimension to get corresponding dimension. 
 - field -- name of the field from which to take the value
 - tokenizer
    - type [ simple, html, unicode ]
    - simple, html, unicode :
      - stopwords -- default is english
        * string -- pre-defined stopword list [none, en, si, es, de]
        * array -- array of stopwords
        * object
          - language -- pre-defined stopword list language 
          - words -- array of stopwords
          - stopwords (default: none)
      - stemmer -- default is no stemmer
        * bool -- true to use porter stemmer
        * object
          - type -- which stemmer to use [porter, none]
          - realWord -- true to use real word surrfice forms and not stemms
      - uppercase (default: true)
 - mode -- how are multi-record cases combined into single vector
   * string [ concatenate, centroid, tokenized]
 - stream -- details on forgetting old IDFs when running on stream
   * field -- (optional) field name which is providing timestamp, if missing system time is used
   * factor -- forgetting factor, by which old IDFs are multiplied after each iteration
   * interval -- time between iterations when factor is applied, standard JSon time format is used to specify the interval duration (TODO: link describing TTm::GetMSecsFromJsonVal format)

### Join
 - bucketSize -- size of bucket in which we group consecutive records, default is 1

### Pair
 - first -- JSon defining first feature extractor
 - second -- JSon defining second feature extractor

### Date window
 - unit -- how granular is the time window [day (default), week, month, year, 12hours, 6hours, 4hours, 2hours, hour, 30minutes, 15minutes, 10minutes, minute, second]
 - window -- size of the window (default is 1)
 - normalize -- default is false
 - start, end -- define the window period, if not provided inferred from data during update phase

### Javascript function callback (type : "jsfunc")
The callback function should take a record as input and return a number or a dense vector (a result of la.newVec for example)
 - name -- feature name (string)
 - fun -- javascript function callback
 - dim -- dimension of the feature extractor (default = 1)

## Example
```JavaScript
ftrSpace = qm.analytics.newFeatureSpace([ 
  { type: 'text', source: { store: 'Movies' }, field: 'Title' },
  { type: 'text', source: { store: 'Movies' }, field: 'Plot' },
  { type: 'join', source: { store: 'Movies' }, join: 'Actor' },
  { type: 'join', source: { store: 'Movies' }, join: 'Director' },
  { type: 'numeric', source: { store: 'Movies' }, field: 'Rating', normalize: true },
  { type: 'jsfunc', source: { store: 'Movies' }, name : 'titleCharCount', dim : 1, fun : function(rec) {return rec.Title.length;}},
  { type: 'jsfunc', source: { store: 'Movies' }, name : 'titleAndPlotCharCount', dim : 2, fun : function(rec) {return la.newVec([rec.Title.length, rec.Plot.length]);}},
]);
```