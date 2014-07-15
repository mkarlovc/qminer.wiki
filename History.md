History of QMiner:
 - **2010 January**	Basic framework implemented, includes core abstractions such as data stores and inverted index
 - **2010 April**	First version of feature extractors (link between data storage and learning algorithms)
 - **2010 May**	Aggregation of records using (text) mining algorithms (descriptive and distinctive keywords,  histograms)
 - **2010 May**	Web service API
 - **2011 January**	First application of QMiner to sensor data (http://sensors.ijs.si)
 - **2011 November**	Second version of feature extractors (support for richer and more varied features, improved speed performance)
 - **2012 May**	Rich query language based on JSon format (before this was only possible directly from C++ code)
 - **2012 June**	Basic support for multi-threaded processing
 - **2012 August**	Added support for aggregators of data streams; included aggregator of 
	basic statistics (counts, variance); added Document Atlas visualization and clustering
 - **2012 September**	Integrated V8 JavaScript engine, started exposing core functionality through QMiner JavaScript API
 - **2012 November**	Data schema can be specified in configuration file, removing need to implement data stores directly in C++
 - **2012 December**	First version of failover implemented (testing not yet fully completed);
	Implemented web-based user interface for specifying data schema.
 - **2013 February**	First standalone version of QMiner which can be used without any C++

Note: history strictly refers to QMiner and omits previous reincarnations, such as NYT Miner  and BT Alarms
