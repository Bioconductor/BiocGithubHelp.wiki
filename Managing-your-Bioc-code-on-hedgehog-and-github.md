# Introduction

This page describes how Joe User manages his Bioconductor package `joemisc` on two different repositories, and keeps the source and commit messages in sync. He shares the same username `joer` on Bioconductor `hedgehog` svn server and on github. 

Concious of the importance of source code tracking, he created his github repo early in the `joemisc` development, as described [here](https://help.github.com/articles/create-a-repo). The github remote repository is `git@github.com:joer/joemisc.git`.

After long hours of [work](http://www.bioconductor.org/developers/package-guidelines/), refining his `S4` classes and his package vignette, he successfully [submits](http://www.bioconductor.org/developers/package-submission/) `joemisc` to Bioconductor. His package now also has a home on the Bioc svn server: `https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/joemisc`. He could delete the github repository and work exclusively with svn, but he likes github - the interface is clean, he likes the issue tracker, has a wiki describing some aspects of the package and does not want to abandon the git log and all the carefully written commit messages. 

**NB:** It seems that fetching a remote svn branch does not work anymore in git > 1.8.3. Let us know if you have additional details.

# A solution

[`git-svn`](http://git-scm.com/docs/git-svn) is apparently exactly what he is looking for: - _Bidirectional operation between a Subversion repository and git_ - groovy!

## Configuration

To prepare a directory containing an existing git repository for remote svn tracking and to create a local tracking branch, Joe runs the following set of git commands:

```
git config --add svn-remote.hedgehog.url https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/joemisc
git config --add svn-remote.hedgehog.fetch :refs/remotes/hedgehog
git svn fetch hedgehog 
git checkout -b remotes/hedgehog
git svn rebase hedgehog
```

The two first lines create `hedgehog`, defining the remote svn repository to be fetched and tracked using `git-svn`. The name is arbitrary. These two commands produce the following section in `.git/config`:

```
[svn-remote "hedgehog"]
	url = https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/joemisc
	fetch = :refs/remotes/hedgehog
```

The third line fetches the svn repo from Seattle. To avoid fetching the 70000+ commits of subversion repository since early 2002, Joe could also use `git svn fetch hedgehog -r 70455:HEAD`, as revision 70455 is the first one that is relevant for his `joemisc` package. 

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
This configuration file can be edited or even created manually from scratch.

Joe has now two local git branches

```
joe@elyacin:~/dev/joemis$ git branch 
* local-hedgehog
  master
```

`local-hedgehog` tracks the remote svn branch on the `hedgehog` svn server in Seattle. `master` is the local branch that tracks the remote `origin` pointing at your GitHub repo.

## Usage

Joe is now ready to implement his latest feature in `joemisc`. He uses `local-hedgehog`, makes a couple of changes to `R/kungfoo.R`, updates his package version in `DESCRIPTION` references the changes in the `NEWS` file. He then adds and commits these changes to the local `local-hedgehog` branch with `git commit -am "updated high kick function"`. So far, these offline commits only exist locally, in the `local-hedgehog` branch. The svn server in Seattle and the github repositories are not updated. Joe can do as many local commits as he wants before propagating his updates remotely.

### Pushing to the remote svn branch

To push his local changes to Seattle, Joe just needs to

```
git svn dcommit
```

This effectively commits each diff from the local branch directly to the svn repository in Seattle, as well as the git commit message. See this [page](https://github.com/Bioconductor/BiocGithubHelp/wiki/Preserve-git-committer-in-dcommit) to preserve the original committer's name in the svn commit message.

### Pushing to github

To push his latest changes to github, Joe first checks out the `master` branch with `git checkout master`. 

```
joe@elyacin:~/dev/joemisc$ git checkout master 
Switched to branch 'master'
joe@elyacin:~/dev/joemisc$ git branch 
  local-hedgehog
* master
```

This branch has not incorporated the changes committed to `local-hedgehog`. It needs first to be merged to update the local tree and the pushed to github:

```
git merge local-hedgehog
git push origin master
```

### Pulling down changes made directly to the svn server

Joe runs `git svn rebase`, to pull down any changes on the server and update the local working tree. This is equivalent to the `svn update` command.

# Example configuration files

For the `BiocParallel` ([github](https://github.com/Bioconductor/BiocParallel)/[svn](https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/BiocParallel/)) package

```
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
[remote "origin"]
	fetch = +refs/heads/*:refs/remotes/origin/*
	url = git@github.com:Bioconductor/BiocParallel.git
[branch "master"]
	remote = origin
	merge = refs/heads/master
[svn-remote "hedgehog"]
	url = https://hedgehog.fhcrc.org/bioconductor/trunk/madman/Rpacks/BiocParallel
	fetch = :refs/remotes/hedgehog
[branch "local-hedgehog"]
	remote = .
	merge = refs/remotes/hedgehog
```

# Conclusion

If you're happy and you know it...

# When `git` and `svn` get out of sync

The dreadful message indicating that this got out of sync is `Unable to determine upstream SVN information from working tree history`. This can happen, for example if one does not `git svn rebase` but changes were commit to `hedgehog` independently. Inspect you git log with `git log --graph --decorate --pretty=oneline --abbrev-commit --all` to identify such cases. 

Useful references to sort such cases out are 
- http://stackoverflow.com/questions/9805980/unable-to-determine-upstream-svn-information-from-working-tree-history
- http://eikke.com/importing-a-git-tree-into-a-subversion-repository/

# References

* [Selective import of SVN branches into a git/git-svn repository](http://ivanz.com/2009/01/15/selective-import-of-svn-branches-into-a-gitgit-svn-repository/) 
* [How do I tell git-svn about a remote branch created after I fetched the repo?](http://stackoverflow.com/questions/296975/how-do-i-tell-git-svn-about-a-remote-branch-created-after-i-fetched-the-repo)
* [git-svn(1) Manual Page](http://git-scm.com/docs/git-svn)
* Section [8.1 Git and Other Systems - Git and Subversion](http://git-scm.com/book/ch8-1.html) from the [Pro Git book](http://git-scm.com/book/).