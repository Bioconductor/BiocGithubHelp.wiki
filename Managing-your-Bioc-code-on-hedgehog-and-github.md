# Introduction

This page describes how Joe User manages his Bioconductor package `joemisc`. He shares the same username `joer` on Bioconductor `hedgehog` svn server and on github. Concious of the importance of source code tracking, he created his github repo early in the `joemisc` development, as described [here](https://help.github.com/articles/create-a-repo). The remote repository is `git@github.com:joer/joemisc.git`.

After long hours of [work](http://www.bioconductor.org/developers/package-guidelines/), refining his `S4` classes and his package vignette, he successfully [submits](http://www.bioconductor.org/developers/package-submission/) `joemisc` to Bioconductor. His package now also has a home on the Bioc svn server: `https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/Biobase`. He could delete the github repository and work exclusively with svn, but he likes github - the interface is clean, he likes the issue tracker, has a wiki describing some aspects of the package and does not want to abandon the git log and all the carefully written commit messages. 

# A solution

[`git-svn`](http://www.kernel.org/pub/software/scm/git/docs/git-svn.html) is apparently exactly what he is looking for: _Bidirectional operation between a Subversion repository and git_. 

## Configuration

```
git config --add svn-remote.joemisc.url https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/Biobase
git config --add svn-remote.joemisc.fetch :refs/remotes/joemisc
git svn fetch joemisc 
git checkout -b bioc-joemisc -t joemisc
git svn rebase joemisc
```

The two first lines ...

To avoid fetching all the svn commits, Joe could also use `git svn fetch joemisc -r70455`, as revision 70455 is the first one that is relevant for his `joemisc` package. 

## Usage

# Conclusion

# References