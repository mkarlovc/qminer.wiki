Description of parameters for declaring new stream aggregates

### Stream Aggregate
 - type - aggregate type
 - name - aggregate name

### Time Stream Aggregate
 - store - store name (implicit when called on a store in JavaScript API)
 - timeField - time field name
 - window 
   - object: { $value:123, $unit:second }
     - units: second, minute, hour, day
     - number of miliseconds

### Time Num Stream Aggregate (+ Time Stream Aggregate)
 - field - numeric field name

### Time Item Stream Aggregate (+ Time Stream Aggregate)
 - join - json describing one or more joins (if null, no join)
 - field - item field name

### Count Aggregate (+ Time Stream Aggregate)

### Time series tick [timeSeriesTick]
 - timestamp - field name providing time (must be datetime)
 - value - field name providing value (must be float)

### Ema Aggregate [ema]
 - emaType - interpolation used in ema [previous, linear, next]
 - interval - time interval for definition of decay (milliseconds)
 - initWindow - time window of requiered values for initialization (milliseconds)
 - inAggr - input aggregate implementig time series interface (E.g. tick)

### Resampler [resampler]
 - store - name of the input store (implicit when called on a store in JavaScript API)
 - outStore - where to store resampled records
 - timestamp - field from input store providing time
 - fields - array of fields to be interpolated
   - name - name of the field (must be of type float)
   - interpolator - type of interpolator to use [previous]
 - createStore - true when outStore should be first created, default is false
 - start - time when the interpolation starts
 - interval - number of milliseconds between resampled records

### Merger [stmerger]
The merger component takes as input multiple time series sampled at different times and produces s single time series sampled at all the input times.

Note: The merger does not produce any output until all the time series are defined (e.g. has received at least one input from each series).

For example when merging time series sampled at S0 = (t_00, t_01, t_02, ...) and S1 = (t_10, t_11, t_12, ...) where t_00 < t_10 < t_01 < t_02 < t_11 < ..., the merger will output a joined time series sampled at S01 = (t_10, t_01, t_02, t_11, ...).

The interpolation method for each time series can be set using the 'interpolation' parameter.

 - outStore - where to store resampled records
 - createStore - true when outStore should be first created, default is false
 - onlyPast - This optional parameter specifies weather the merger should write records to the output store only after it has seen at least one future record. When using multiple interpolators that extrapolate future values and multiple time series have the same time stamp t_0, the mergers default behavior is to only output one time series correctly, the others will retain their past values. When this flag is set to 'true', the merger will wait until at least one point with a timestamp greater then t_0 arrives before writing to the output store thus providing the correct result at t_0.
 - timestamp - datetime field name in output store
 - fields - array of fields from different stores to be merged to output store
   - source - from which store are input fields (string or object)
      - string - store name
      - object
        - store - start store name
        - join - join field name
   - inField - field name in source store
   - outField - field name in output store
   - interpolation - type of interpolator to use. For more details check the section about interpolators
   - timestamp: provide timestamp field from start store

## Example
```JavaScript
qm.newStreamAggr({
    type: 'stmerger', name: 'merged',
    outStore: 'mergedStore', createStore: false,
    timestamp: 'DateTime',
    fields: [
      { source: 'weatherStore', inField: 'temperature', outField: 'Temperature', interpolation: 'previous', timestamp: 'time' },
      { source: 'trafficStore', inField: 'NumOfCars', outField: 'NumOfCars', interpolation: 'linear', timestamp: 'DateTime' },
      { source:  { store: 'trafficStore', join: 'measuredBy' }, inField: 'SpeedLimit', outField: 'SpeedLimit', interpolation: 'linear', timestamp: 'DateTime'},
      { source:  { store: 'eventLog', join: 'EventInfo' }, inField: 'Priority', outField: 'EventPriority', interpolation: 'current', timestamp: 'time'}
    ]
});
```