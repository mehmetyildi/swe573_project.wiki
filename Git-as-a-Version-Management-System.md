### 1. Create a new repository on command line

    `echo "# swe573_project" >> README.md`
    `git init`
    `git add README.md`
    `git commit -m "first commit"`
    `git remote add origin https://github.com/mehmetyildi/swe573_project.git`
    `git push -u origin master`

### 2. Push an existing repository from the command line

    `git remote add origin https://github.com/mehmetyildi/swe573_project.git`
    `git push -u origin master`

### 3. import code from another repository
You can initialize this repository with code from a Subversion, Mercurial, or TFS project.

# BASICS
* Git stores the data as snapshots of a miniature system filesystem. It does not store data as changes to a base version of each file
* To be efficient, if files have not changed, Git doesn’t store the file again, just a link to the previous identical file it has already stored. Git thinks about its data more like a stream of snapshots.

![](https://git-scm.com/book/en/v2/images/snapshots.png)

* Most operations in Git need only local files and resources to operate — generally no information is needed from another computer on your network.For example, to browse the history of the project, Git doesn’t need to go out to the server to get the history and display it for you — it simply reads it directly from your local database. This means you see the project history almost instantly.
* Everything in Git is check-summed before it is stored and is then referred to by that checksum. This means it’s impossible to change the contents of any file or directory without Git knowing about it.
* When you do actions in Git, nearly all of them only add data to the Git database. It is hard to get the system to do anything that is not undoable or to make it erase data in any way. 
* Git has three main states that your files can reside in: committed, modified, and staged:

   1. **Committed **means that the data is safely stored in your local database.
   2. **Modified **means that you have changed the file but have not committed it to your database yet.
   3. **Staged **means that you have marked a modified file in its current version to go into your next commit snapshot.

![](https://git-scm.com/book/en/v2/images/areas.png)

* The basic Git workflow goes something like this:

   1. You modify files in your working tree.

   2. You selectively stage just those changes you want to be part of your next commit, which adds only those changes to the staging area.

   3. You do a commit, which takes the files as they are in the staging area and stores that snapshot permanently to your Git directory.