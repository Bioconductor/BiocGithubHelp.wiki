[ [WIKI HOME](https://github.com/Bioconductor/githubCribsheet/wiki/cribsheet)]

Overview of basic operations

 * Making changes to your <b>working copy</b> propagate them to <b>BOTH</b> of your repos:
    * Add some text to REAMDE.md, whose contents you originall created at the github website
    * git diff README.md will report differences between your <b>local repo</b> and your <b>working copy</b>
    * update the <b>local repo</b>:  
        <code> git commit -m "added one line, modifying my local working copy" README.md</code>
    * update <b>github</b>: 
        <code> git push</code>
    * make sure your <b>local repo</b> and <b>working copy</b> have a record of the update 
      you just did to the <b>github repo</b>:   <code>git pull</code>
