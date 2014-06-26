Introduction
------------

Generic store is initialized using a predefined schema written in Json format.

Definition
----------

Field typs:

	FieldTypeMap.AddDat("int") = oftInt;
	FieldTypeMap.AddDat("int_v") = oftIntV;
	FieldTypeMap.AddDat("uint64") = oftUInt64;
	FieldTypeMap.AddDat("string") = oftStr;
	FieldTypeMap.AddDat("string_v") = oftStrV;
	FieldTypeMap.AddDat("bool") = oftBool;
	FieldTypeMap.AddDat("float") = oftFlt;
	FieldTypeMap.AddDat("float_pair") = oftFltPr;
	FieldTypeMap.AddDat("float_v") = oftFltV;
	FieldTypeMap.AddDat("datetime") = oftTm;
	FieldTypeMap.AddDat("num_sp_v") = oftNumSpV;
	FieldTypeMap.AddDat("bow_sp_v") = oftBowSpV;

Time window units:

	TimeWindowUnitMap.AddDat("hour", "h");
	TimeWindowUnitMap.AddDat("minute", "i");
	TimeWindowUnitMap.AddDat("second", "s");
	TimeWindowUnitMap.AddDat("day", "d");
	TimeWindowUnitMap.AddDat("month", "m");
	TimeWindowUnitMap.AddDat("week", "w");

Definition format:

	{
	  // basic store definitions
	  "id" : 0, // optionall, automatically assigned when not specified
	  "name" : "Movies", // store name most be specified
	  // list of fields
	  "fields": [
	    {
	      "name" : "Title", // obligatory
	      "primary" : true, // field corresponds to record name, default is false
	      "type" : "string", // obligatory
	      "null" : false, // can the field be left emtpy, default is false 
	      "store" : "cache", // how is the fields stored, default is memory (options: memory, cache)
	      "default" : value, // default value for field, when not specified, default is no-default-value
	      // following parameters specific for strings (some other types as well?)
	      "codebook" : true, // true if the values of a field be stored in a codebook (sifrant),
	                 // and use just IDs to represent them internally
	      "shortstring" : true, // strings no longer then 127 characters
	    },
	    ...
	  ],
	  // list of joins
	  "joins": [
	    {
	      "name" : "Director", // obligatory
	      "type" : "field", // for field joins, automaticlly create corresponding field 
	                // (e.g. DirectorId in TOgMovieStore)
	      "store" : "People", // name of store joined using "Director" join
	      "inverse" : "Directed" // name of inverse join, when exists
	    },
	    {
	      "name" : "Actor", // obligatory
	      "type" : "index", // this is an index joins, no additional work requried to register it
	      "store" : "People"
	    }
	  ],
	  // list of index keys
	  "keys" : [
	    {
	      "field" : "Title", // values from which field are indexed using this key
	      "name" : "TitleTxt", // not necessary, when not specified just use neme of the field
	      "type" : "text", // register as free-text search key (e.g. movie with title "Bad Plot" 
	               // can be retrieved by either words -- "bad" or "plot")
	      "vocabulary" : "voc_01" // not necessary, provides means to share same WordVoc between
	                  // multiple keys (via OgBase->NewIndexWordVoc())
	    },
	    {
	      "field" : "Title", // here we don't need name, as key name will be same as field name
	      "type" : "value", // records can only be retrieved using full value of the field
	                // (e.g. movie with title "Bad Plot" can be retrieved only by full name)
	    },
	    {
	      "field" : "Plot", // here we don't need name, as key name will be same as field name
	      "type" : "text",
	      "vocabulary" : "voc_01" // share vocabulary with TitleTxt key
	    },
	    // ...
	  ],
	  // store-level parameters
	  "window" : 1000, // keep only last 1000 records
	  "timeWindow" : { // keep only records within specified time window
	    "duration" : 24, // size of time window
	    "unit" : "hour", // in which unit the duration is specified
	    "field" : "PublicationTime" // which field to use for the record time information
	                  // when non specified, use insertion time (automatically
	                  // add it as an additional field to the store)
	  }
	}

Tokenizers for text keys:

  - tokenizer
    - type [ simple, html, unicode ]
    - simple, html, unicode :
      - stopwords (default: none)
      - stemmer (default: none)
      - uppercase (default: true)