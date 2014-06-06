## Features
- User interface:
  - Reusable D3 visualizations for common scenarios (time series, histograms, bar charts, maps, etc.)
  - Administrative interface for monitoring stores, resources, etc.
- JavaScript APIs:
  - Upgrade stream aggregate base and stream aggregates to full JavaScript objects
  - Add ability to create new stream aggregates in JavaScript
- Analytic layer
  - Integrate SNAP as source of graph features
  - Replace current SVM implementatiuon with stochastic gradient descent which scales better
  - Classification and clustering using inverted index to speed-up and scale
- Data layer:
  - Integrate index locality sensitive hashing index for sparse vectors
  - Integrate B-tree index for linearly ordered types (e.g. integers, dates)
  - Indexing using SNAP network structures
- Integration with other services
  - Support for calling [enrycher](http://enrycher.ijs.si/)
  - Support for simple pulling of data from Twitter, [Newsfeed](http://newsfeed.ijs.si), etc.
  - Integrate Text Garden crawler as data input

## Deployment issues
- Linux: get rid of gcc 4.6 dependency (build it with the latest gcc)
- Windows: visual studio 2013: PRLOQO problems (SVM), v8, libuv
- Node.js: depend on Node.js only