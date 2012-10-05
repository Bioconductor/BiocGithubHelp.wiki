[ [WIKI HOME](https://github.com/Bioconductor/githubCribsheet/wiki/cribsheet)]

A terse guide.  I have a ~/github directory on my personal computer, a Parameters repo on github, and an RpacksTesting/Parameters package directory on hedgehog.

<pre>cd ~/github
git svn clone https://hedgehog.fhcrc.org/bioconductor/trunk/madman/RpacksTesting/Parameters
<font color='green'><i>Checked out HEAD:
      https://hedgehog.fhcrc.org/bioconductor/trunk/madman/RpacksTesting/Parameters r69578</i></font>
cd Parameters
git remote add origin https://github.com/pshannon-bioc/Parameters.git
git pull origin master
git commit -m "merged empty github Parameters repo with this one"
git push -u origin master
<font color="green"><i>     Counting objects: 120, done.
     Delta compression using up to 4 threads.
     Compressing objects: 100% (114/114), done.
     Writing objects: 100% (119/119), 60.04 KiB, done.
     Total 119 (delta 47), reused 0 (delta 0)
     To https://github.com/pshannon-bioc/Parameters.git
        9a6d5ea..87e7e78  master -> master
     Branch master set up to track remote branch master from origin.</i></font>
</pre>