Before manually creating configuration file, make sure to check [how to create a new QMiner project](Introduction). Most applications do not need specifics described here.

## Configuration file

```JavaScript
	{
		"database": "data/",
		"port" : 3000,
		"unicode": "qm_deploy/unicode/UnicodeDef.Bin",
		"cache" : {
			"index": 512,
			"store": 256,
			"stores": [
				{ "name": "Page", "size": 64 },
				{ "name": "Visit1", "size": 128 }
			]
		},
	  	"script": {
			"name": "namespace",
			"file": "file1.js",
			"init": {},
			"include": ["./src/lib", ...],
			"dirs": ["./test", ...]
		},
		"wwwroot": {
			"name": "qm",
			"path": "./wwwroot/"
		} 
	}
```
