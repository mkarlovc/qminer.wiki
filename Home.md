QMiner is an analytics platform for large-scale real-time streams containing structured and unstructured data. It is designed to for scaling to millions of instances on high-end commodity hardware, providing efficient storage, retrieval and analytics mechanisms with real-time response.

**[The main project homepage](http://qminer.ijs.si/)**

QMiner is developed in collaboration between [AILab](http://ailab.ijs.si/) at [Jozef Stefan Institute](http://www.ijs.si/) and [Quintelligence](http://quintelligence.com).

Documentation
------------------

+ [Quick Start](wiki/Quick-Start)
  + [Linux Installation](wiki/Installation-in-Linux)
  + [Windows Installation](wiki/Installation-in-Windows)
+ [Example](wiki/Example)
+ [JavaScript API](wiki/JavaScript)
+ [Store definition](wiki/Store-definition)
+ [Query Language](wiki/Query-Language)
+ [Stream Aggregates](wiki/Stream-Aggregates)
+ [Feature Extractors](wiki/Feature-Extractors)
+ [Configuration](wiki/Configuration)
+ [Restore and Failover](https://github.com/qminer/qminer/wiki/Restore-and-Failover)

Codebase
--------

QMiner is build on top of GLib library (src/glib). QMiner also requires the following external libararies, that are included in the repository: [libuv](https://github.com/joyent/libuv) and [V8 3.18](https://code.google.com/p/v8/).

+ [Architecture](wiki/Architecture)
+ [Code Documentation](http://agava.ijs.si/~blazf/qminer/)
+ [GLib Code Documentation](http://agava.ijs.si/~blazf/glib/)
+ [Store Serialization Format](wiki/Store-Serialization-Format)

Issues and roadmap
------------------

+ [Roadmap](wiki/Roadmap)

Acknowledgement
---------------

Parts of the library were developed under [XLike FP7 project](http://www.xlike.org/).