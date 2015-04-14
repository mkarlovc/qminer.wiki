QMiner query language is inspired by [MongoDB](http://www.mongodb.org/display/DOCS/Advanced+Queries) and [Freebase](http://wiki.freebase.com/wiki/MQL) JSON-like query languages.

Why JSON?
---------
Query language becomes first-class citizen in JavaScript.

Semi-formal definition
----------------------

Simple AND queries look as follows:
```javascript
{ $from: <store>, <field1>: <value1>, <field2>: <value2> }
```

If there are more values for same field, they can be given in an array, AND is assumed:
```javascript
{ $from: <store>, <field>: [<value1>, <value2>] }
```

Default operator between listed fields is AND. To use OR, one must be explicit:
```javascript
{ $from: <store>, $or : [{<field1>: <value1>}, {<field2>: <value2>}] }
```

For more possible values of single field:
```javascript
{ $from: <store>, <field1>: { $or : [<value1>, <value2>] } }
```

Similarly, NOT operator can be specified as follows:
```javascript
{ $from: <store>, <field1>: <value1>, $not : { <field2>: <value2> } }
```

Range operators (<, >) and non-equality (!=) are used as follows:
```javascript
{ 
  $from: <store>,
  <field1>: {$ne: <value1>},
  <field2>: {$gt: <value2>},
  <field3>: {$lt: <value3>} 
}
```

Location queries can be limited by radius (in meters) or by number of records:
```javascript
{ 
  $from: <store>,
  <field1>: { $location: [<latitude>, <longitude>], $radius: <value_in_meters> },
  <field2>: { $location: [<latitude>, <longitude>], $limit: <value> }  
}
```

Records can be mapped using any defined joins. Result is a set of records from the joined store:
```javascript
{ 
  $join: { 
    $name: <join_name>,
    $query: { $from: <store>, ...}
  } 
}
```

We can have more joins, where AND operator is used to combine record sets:
```javascript
{ 
  $join: [
    { $name: <join_name1>, $query: { $from: <store1>, ...} },
    { $name: <join_name2>, $query: { $from: <store2>, ...} }
  ]
}
```

Joins can be sampled by providing absolute size of the sample:
```javascript
{ 
  $join: { 
    $name: <join_name>,
    $query: { $from: <store>, ...},
    $sample: <sample_size>
  } 
}
```

Queries can be nested. Only stores of leaf nodes need to be specified, rest are inferred. In the following example, the resulting records come from joined store:
```javascript
{ 
  $join: {
    $name: <join_name>
    $query: { $from: <store>, <field1>: <value1> }
  }
  <field2>: <value2> 
}
```

Query can ask for specific record (by name or by id):
```javascript
{ $from: <store>, $record: <record_name> }
{ $from: <store>, $record: <record_id> }
```

This is useful for queries with joins that start from specific record:
```javascript
{             
  $join: {
    $name: <join_name>,
    $query: { $from: <store>, $record: <record_name> }
  }
}
```

Sorting according to the specified field (1 = ascending, -1 = descending), limiting number of results, offsetting (skipping specified number of first records, useful for paging on websites)
```javascript
{ 
  $from: <store>,
  <field1>: <value1>,
  $sort: { <field2>: 1 },
  $limit: <number_of_returned_records>,
  $offset: <number_of_first_records_to_skip>
}
```

Aggregates
----------

Aggregates can be computed over results sets. Aggregate is a structure summarizing some aspect of the result set. For example, it can provide statistics about numerical field, keyword cloud from text field, etc.

Aggregates are specified in an array as follows:
```javascript
{
  /* query */
  $aggr: [ /* ... */ ]
}
```
Each aggregate must either specify aggregation type, or field to be aggregated. When one or more joins are required, they can be specified as well. For example:
```javascript
{ field: <field_name>, join: <join name> }
```

Sequences of joins can be provided in an array. Each join can also have a parameter specifying sample size. For example:
```javascript
//Name and paramters
{"name":"JoinNm", "sample":123}
// array of two joins
[{"name":"JoinNm1", "sample":123}, "JoinNm2"]
```

At the moment the following aggregates are supported (joins are optional in all cases):
```javascript
[
  // histogram
  { type: "histogram", field: <field_name>, join: <join_name>, buckets: <number_of_buckets> },
  // piechart
  { type: "count", field: <field_name>, join: <join_name> },
  // piechart (aggregates by intersecting with the given key)
  { type: "count", key: <key_name>, join: <join_name> },
  // keywords
  { type: "keywords", field: <field_name>, join: <join_name>, sample: <sample_size_for_aggregate> },
  // timeline
  { type: "timeline", field: <field_name>, join: <join_name> }
]
```

Example queries
---------------

Here are few example queries, taken from the [movie sample application](wiki/Example).

1. Find all actors named "john"
```javascript
{ $from: "People", Name: "john" }
```
Translated to code:
```c++
POgQuery Query = TOgQuery::New(MovieBase->OgBase,
  TOgQueryItem(MovieBase->OgBase, "People", "Name", "John"));
```

2. Find all movies with word "lost" in the title or plot
```javascript
{ $from: "Movies", $or: [{ Title: "lost" }, { Plot: "lost" }] }
```
Translated to code:
```c++
POgQuery Query = TOgQuery::New(MovieBase->OgBase,
  TOgQueryItem(oqitOr,
    TOgQueryItem(MovieBase->OgBase, "Movies", "TitleTxt", "last"),
    TOgQueryItem(MovieBase->OgBase, "Movies", "Plot", "last")));
```

3. Find all horror movies with word "lost" in the title or plot
```javascript
{ 
  $from: "Movies", 
  Genres: "horror",
  $or: [ { Title: "lost" }, { Plot: "lost" } ]
}
```
Translated to code (default operator among fields listed in JSON is AND):
```c++
POgQuery Query = TOgQuery::New(MovieBase->OgBase,
  TOgQueryItem(oqitAnd,
    TOgQueryItem(MovieBase->OgBase, "Movies", "Genre", "horror"),
      TOgQueryItem(oqitOr,
        TOgQueryItem(MovieBase->OgBase, "Movies", "TitleTxt", "last"),
        TOgQueryItem(MovieBase->OgBase, "Movies", "Plot", "last"))));
```

4. Find all actors from horror movies with word "lost" in the title or plot
```javascript
{ 
  $join: {
    $name: "Actor",
    $query: { 
      $from: "Movies", 
      Genres: "horror",
      $or: [ { Title: "lost" }, { Plot: "lost" } ],
    }
  }
}
```
Translated to code:
```c++
POgQuery Query = TOgQuery::New(MovieBase->OgBase,
  TOgQueryItem(MovieBase->OgBase, "Actor", -1
    TOgQueryItem(oqitAnd,
      TOgQueryItem(MovieBase->OgBase, "Movies", "Genre", "horror"),
        TOgQueryItem(oqitOr,
          TOgQueryItem(MovieBase->OgBase, "Movies", "TitleTxt", "last"),
          TOgQueryItem(MovieBase->OgBase, "Movies", "Plot", "last")))));
```

5. Find all actors named "john" from horror movies with word "lost" in the title or plot
```javascript
{
  $join: {
    $name: "Actor",
    $query: { 
      $from: "Movies", 
      Genres: "horror",
      $or: [{ Title: "lost" }, { Plot: "lost" }],
    }
  },
  Name: "john"
}
```
Translated to code:
```c++
POgQuery Query = TOgQuery::New(MovieBase->OgBase,
  TOgQueryItem(oqitAnd,
    TOgQueryItem(MovieBase->OgBase, "Actor", -1
      TOgQueryItem(oqitAnd,
        TOgQueryItem(MovieBase->OgBase, "Movies", "Genre", "horror"),
          TOgQueryItem(oqitOr,
            TOgQueryItem(MovieBase->OgBase, "Movies", "TitleTxt", "last"),
            TOgQueryItem(MovieBase->OgBase, "Movies", "Plot", "last"))))),
    TOgQueryItem(MovieBase->OgBase, "People", "Name", "John"));
```