The schema of QMiner stores must be defined when the store is created. Store schema is passed to QMiner in a form of a JSon object.

### Store Name

Each store is uniquely defined by its ID (number) and name (string). The ID is typically assigned automatically and if that case does not need to be mentioned in the store definition. Store name can be composed by from English letters, numbers, `_` or `$` characters. It can only begin with a character.

Example:

	{
		"name": "Movies"
	}

### Fields

Store can have one or more fields. A field is defined by name and type. The names must be unique within the store and must adher to the same rules as store names. Types define what values the field can hold. 

Example:

	{
		"name": "Title",
		"type": "string" 
	}

QMiner support the following field types:

- `int` -- integer
- `int_v` -- vector of integers
- `uint64` -- 64bit unsigned integer (format used for record IDs)
- `string` -- string
- `string_v` -- vector of strings
- `bool` -- boolean
- `float` -- double precision floating point number
- `float_pair` -- a pair of floats, useful for storing geo coordinates
- `float_v` -- vector of floats
- `datetime` -- date and time format, stored in a form of milliseconds since 1600
- `num_sp_v` -- sparse vector (same format as used by QMiner JavaScript linear algebra library)

There are several other parameters for fields:

- `primary` -- Field which can be used to identify record. There can be only one primary field in a store. There can be at most one record for each value of the primary field. Currently following fields can be marked as primary: `int`, `uin64`, `string`, `float`, `datetime`. Primary fields of type `string` are also used for record names. Default is `false`.
- `null` --  When set to `true`, `null` is a possible value for a field. Default is `false`.
- `store` -- Defines where to store the field. The default option is `memory`, which stores the values in RAM. Option `cache` stores the values on disk, with a layer of FIFO cache in RAM, storing the most recently used values. Default is `memory`.
- `default` -- Default value for field when not given for a new record. Default is no-default-value.

The following parameters are available only for string fields:

- `codebook` -- Useful when many records have only few different values of this field. If set to `true`, then a separate table of all values is kept, and records only point to this table (replacing variable string field in record serialisation with fixed-length integer). Useful to decrease memory footprint, and faster to update. Default is `false`.
- `shortstring` -- Useful for string shorter then 127 characters. Default is `false`.

Example:

	fields: [
		{ name: "ID", primary: true, type: "string", shortstring: true },
		{ name: "Source", type: "string", codebook: true },
		{ name: "URL", type: "string", store: "cache" },
		{ name: "DateTime", type: "datetime" },
		{ name: "Title", type: "string", store: "cache" },
		{ name: "Body", type: "string", store: "cache" },
		{ name: "Tokens", type: "string_v", store: "cache", null: true },
		{ name: "Vector", type: "num_sp_v", store: "cache", null: true },
	]
	
### Joins

### Keys

### Time window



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