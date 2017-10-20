Here's an overview of what needs to be done to create a new release. As OpSim is still in a very immature state this list is fairly simple. As time progresses more elements will be added and complexity will increase. At some point we will focuss on automating part of the work.

- [ ] Check the source documentation via the [autodoc](https://github.com/daar/opsim/tree/master/tools/autodoc) tool and document any new items
- [ ] Check compilation via [travis-ci](https://travis-ci.org/daar/opsim) and follow-up on any build errors
- [ ] Tag the release in git e.g. `git tag -a 0.02 -m "OpSim version 0.02"`
- [ ] Create a clean source tree for building (`git clean -n -d -x` *-d=dry run* or clone a new tree)
- [ ] Build a zip release for OpSim on Windows / Linux / Mac via `pmake zip-release`
- [ ] Test each zip release manually and upload to the FTP server for posterity
- [ ] Create a new [release](https://github.com/daar/opsim/releases) on GitHub and attach the zip files
- [ ] Upload a source zipfiles to the FTP server `pmake src-release`
- [ ] Generate and upload the code reference
- [ ] Generate and upload the reference manual
- [ ] Generate and upload the developers reference manual
- [ ] Update the download section on the website
- [ ] Make an announcement on the mailing lists
- [ ] Make an announcement on the website
- [ ] Publish the features page on the website
- [ ] Create a new features page for the next release on the website and start filling that
- [ ] Bump the OpSim version (source & documentation)
- [ ] Start all over again!