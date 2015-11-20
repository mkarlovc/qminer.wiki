Recently implemented stuff is crossed out.

## Short-term goals

**Deployment**:
- Check issues on GitHub
  - Add sampling stuff
  - Check error handling
  - Store.push should take JS objects
- New simpler website (hosted on github?)
  - Logo (Katja?)
  - Gather examples of good websites for software packages (e.g. knockout.js tutorial)
  - Check bootstrap themes (http://themes.getbootstrap.com/products/marketing)
  - Make Tonic notebooks from examples
  - Make animated gifs from tonic notebooks
  - Create Twitter account with announcements
- Jan to add perceptron to analytics.js
- BlazF to add "lloyd" online clustering to analytics.js
- Remove LAPACKE dependency 
- Move lock to base and keep it if base is open in write mode
- Environment path (QMINER_HOME) now points to glib/bin, which is not ideal
- Make sure that Node.JS and Json side uses unix timestamp * 1000 and C++ uses Windows time stamp (e.g., recordSet.getVector, store.getVector, stream aggregates)
- Add option to value key index which lets us ignore character cases (EriK -> erik)
- Change all code to use 4-space instead of tab, add tests to enforce this
- Snap documentation
- Refresh qminer Wiki and README.md
  - Add links to examples
- Base-level statistics on memory usage and other resources and activities
- Small field joins
- Memory usage statistics for stores and base

**Analytics unit tests, examples and documentation**: 
- ThresholdModel
- active learning

**Tests**:
- Travis should run C++ tests on commits
- Examples from /examples/ should be executed as tests, including servers
  - ~~BlazK has example of how to test servers~~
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
