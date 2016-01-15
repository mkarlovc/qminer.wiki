Publishing a new release

1. Change log (on GitHub)
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_master`
3. Update documentation.
4. Update version: `npm version [major|minor|patch] -m "New release: %s [publish binary]"`
5. Push local clone to qminer/qminer
6. Create new release on GitHub
7. Update os-x branch (instructions below)
8. Build and publish ARMv7 (manual)
9. Wait for 20 minutes so binaries for new version are created
10. Publish to NPM: `npm publish`
11. Send email to qminer mailing list

Publish osx-binaries:

1. `git config --global merge.ours.driver true`
2. Create local clone of qminer/qminer: `git clone git@github.com:qminer/qminer.git qminer_osx`
3. CD to `qminer_osx` and `git checkout -b osx-binaries origin/osx-binaries`
4. `git merge master -m "[publish binary]"`
5. `git push origin osx-binaries:osx-binaries`

The osx-binaries branch should never be edited (except for .travis.yml if necessary) and one should never merge from osx-binaries to master. Only merge changes from master to osx-binaries so that the osx binaries are built by travis and published to amazon s3. Two files are always ignored (see .gitattributes): .travis.yml and appveyor.yml.