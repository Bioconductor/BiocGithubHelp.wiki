[ [WIKI HOME](https://github.com/Bioconductor/githubCribsheet/wiki/cribsheet)]

In the previous page we cloned a Bioc SVN repoisitory into a git on your personal computer, and into a centralized github repo.

Let's assume that you made some changes to the code, working in your local repo, and then pushed them up to github.  Now it is time to commit all of those changes back to the Bioc SVN.  You do this from your local repo, that is, your working directory on your personal computer.  Just one command is needed:

<pre>
<code>git svn dcommit</code>
<font color="green"><i>Committing to https://hedgehog.fhcrc.org/bioconductor/trunk/madman/RpacksTesting/Parameters ...
        A       README.md
Committed r70233
        A       README.md
r70233 = 11639b27e3acf5254b1ee677f9b00a70c4553313 (refs/remotes/git-svn)
No changes between current HEAD and refs/remotes/git-svn
Resetting to the latest refs/remotes/git-svn
Unstaged changes after reset:
M       R/Parameters-class.R
        M       R/Parameters-class.R
Committed r70234
        M       R/Parameters-class.R
r70234 = 305796a6ce718c6531e592f8e600c2887764fbf3 (refs/remotes/git-svn)
No changes between current HEAD and refs/remotes/git-svn
</i></font>
Resetting to the latest refs/remotes/git-svn
