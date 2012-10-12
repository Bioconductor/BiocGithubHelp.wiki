# Introduction

This page describes how Joe User manages his Bioconductor package `joemisc` on two different repositories, and keeps the source and commit messages in sync. He shares the same username `joer` on Bioconductor `hedgehog` svn server and on github. 

Concious of the importance of source code tracking, he created his github repo early in the `joemisc` development, as described [here](https://help.github.com/articles/create-a-repo). The github remote repository is `git@github.com:joer/joemisc.git`.

After long hours of [work](http://www.bioconductor.org/developers/package-guidelines/), refining his `S4` classes and his package vignette, he successfully [submits](http://www.bioconductor.org/developers/package-submission/) `joemisc` to Bioconductor. His package now also has a home on the Bioc svn server: `https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/Biobase`. He could delete the github repository and work exclusively with svn, but he likes github - the interface is clean, he likes the issue tracker, has a wiki describing some aspects of the package and does not want to abandon the git log and all the carefully written commit messages. 

# A solution

[`git-svn`](http://www.kernel.org/pub/software/scm/git/docs/git-svn.html) is apparently exactly what he is looking for: _Bidirectional operation between a Subversion repository and git_. 

## Configuration

To prepare the remove svn tracking and create a local tracking branch, Joe runs the following set of git commands:

```
git config --add svn-remote.hedgehog.url https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/joemisc
git config --add svn-remote.hedgehog.fetch :refs/remotes/joemisc
git svn fetch hedgehog 
git checkout -b local-hedgehog -t hedgehog
git svn rebase hedgehog
```

The two first lines create `hedgehog`, defining the remote svn repository to be fetched and tracked using `git-svn`. The name is arbitrary. These two commands produce the following section in `.git/config`:

```
[svn-remote "hedgehog"]
	url = https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/joemisc
	fetch = :refs/remotes/hedgehog
```

The third line fetches the svn repo from Seattle. To avoid fetching the 700000+ commits of subversion repository since early 2002, Joe could also use `git svn fetch hedgehog -r70455`, as revision 70455 is the first one that is relevant for his `joemisc` package. 

The fourth line creates and checks out a new local git branch, `local-hedgehog`, that will track `hedgehog` in Seattle, and adds the following in `.git/config`:

```
[branch "local-hedgehog"]
	remote = .
	merge = refs/remotes/hedgehog
```

Finally, `rebase` updates the working tree with the latest remote svn changes. This is equivalent as `svn update`.

The final configuration chunks that have been created look like this
```
[svn-remote "hedgehog"]
	url = https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/joemisc
	fetch = :refs/remotes/hedgehog
[branch "local-hedgehog"]
	remote = .
	merge = refs/remotes/hedgehog
```
This configuration file be edited or even created manually from scratch.

Joe has now two local git branches

```
joe@elyacin:~/dev/joemis$ git branch 
* local-hedgehog
  master
```

`local-hedgehog` tracks the remove svn branch on the `hedgehog` svn server in Seattle. `master` is the local branch that tracks the remote `origin` pointing at your GitHub repo.

## Usage

# Conclusion

If you're happy and you know it...


# References