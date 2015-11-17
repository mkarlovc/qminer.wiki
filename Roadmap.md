Recently implemented stuff is crossed out.

## Short-term goals

**Deployment**:
- Remove npm dependencies
  - only `sget` left
- ~~Remove C++ dependencies (uuid)~~
- Check issues on GitHub
  - Add sampling stuff
  - Check error handling
  - Store.push should take JS objects
- ~~Check all cpp/h/js have correct license~~
- New simpler website (hosted on github?)
  - Logo (Katja?)
  - Gather examples of good websites for software packages (e.g. knockout.js tutorial)
  - Check bootstrap themes (http://themes.getbootstrap.com/products/marketing)
  - Make Tonic notebooks from examples
  - Make animated gifs from tonic notebooks
  - Create Twitter account with announcements
- ~~Access to package version in node (qm.version?)~~
- ~~Check if analytics.js is mostly complete (covers most learning scenarios)~~
- ~~Update documentation for analytics.js models to make clear they can load from file streams~~
- Jan to add perceptron to analytics.js
- BlazF to add "lloyd" online clustering to analytics.js
- ~~Jan to fix active learning~~
- ~~BlazK to add regression metrics to analytics.js~~
- Remove LAPACKE dependency 
- Move lock to base and keep it if base is open in write mode
- Environment path (QMINER_HOME) now points to glib/bin, which is not ideal
- Make sure that Node.JS and Json side uses unix timestamp * 1000 and C++ uses Windows time stamp (e.g., recordSet.getVector, store.getVector, stream aggregates)
- ~~Extend featureSpace->GetFullV ability to use only one extractor to all similar functions~~
- Add option to value key index which lets us ignore character cases (EriK -> erik)
- Change all code to use 4-space instead of tab, add tests to enforce this
- Snap documentation
- Refresh qminer Wiki and README.md
  - Add links to examples
- Base-level statistics on memory usage and other resources and activities

**Analytics unit tests, examples and documentation**: 
- ~~classification metrics~~
- ~~preprocessing~~
- ThresholdModel
- active learning
- ~~tokenizer~~

**Tests**:
- ~~Check skipped tests in /test/nodejs/~~
- Travis should run C++ tests on commits
- ~~Cleanup tests with excessive outputs~~
- Examples from /examples/ should be executed as tests, including servers
  - ~~BlazK has example of how to test servers~~
- ~~Remove all lines starting with //! (except //!STARTJSDOC and //!ENDJSDOC)~~
- Snap tests
- Regression tests measuring performance: 
  - Things to test: linalg, analytics, storage, indexing, stream aggregates
  - Submit context: report uptime, usage at start and end
  - Somebody to prepare a template
  - Jan: linalg (speed, accuracy)
  - BlazF: storage, indexing (speed, disk and memory usage)
  - BlazK: analytics (speed, scores)
  - Mario: analytics (speed, scores)

**Examples**:
- Rewrite some examples to [tonic](https://tonicdev.com)
  - Make them short and clear
  - Each example should have clear and focused mission
- ~~Cleanup non-working examples~~
- ~~Snap examples~~
- ~~Text:~~
    - ~~BlazF fix movies.js~~
    - ~~Erik clean spamfilter.js as discussed~~
    - ~~Jan check twitter.js~~
- ~~Time series:~~
    - ~~Erik change IP in streamaggr to localhost and add package.json to handle depandencies~~
    - ~~Jan check timeseries.js~~
- ~~Graphs:~~
    - ~~Mario will fix graph examples, reduce to only one example~~
- ~~Analytics:~~
    - ~~Jan check nnet.js~~
- ~~Rest:~~
    - ~~Hide Hoeffding until it gets some attention~~
    - ~~Kenda check Kalman -- in october~~
    - ~~Deprecate timeseriesPlot and updatingTimeseriesPlot~~