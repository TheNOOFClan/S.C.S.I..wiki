# How Branches work
Branches in this repository somewhat correspond to S.C.S.I.'s [[Versioning System.|Versioning-and-merge-hierarchy]]
## The Build Branch/Fork
Each contributor has their own branch/fork and merge into the minor branch; this is called the build branch/fork. After the contributor feels like they have fixed a bug or added a feature they submit a pull request to the minor branch.
## The Minor Branch
The minor branch is where all the pull requests from the individual build branches/forks go to. This is like a nightly build and may be more or less reliable. After a milestone has been achieved or timed out a pull request to the major branch is submitted.
## The Major Branch
The major branch is where the fixes and additions from a milestone are ready for a promotion. This branch should be more reliable than the minor branch but not as up to date. After 10 successful merges from the minor branch, or where members from [TheNOOFClan](https://github.com/TheNOOFClan) see adequate, a pull request to the master branch is submitted.
## The Master Branch
The master branch is where the fixes and additions from multiple milestones are seen as ready for general use. After a successful merge from the major branch a release will be made; you can still use versions from the major, minor, or build branches but the master release may be better for server hosts that don't want to be downloading a new version everyday and having to submit issues. 