
**Note that** The main logic of this tutorial is a contribution of the post 'https://saintgimp.org/2013/01/22/merging-two-git-repositories-into-one-repository-without-losing-file-history/'.

### How to combine multiple github repositories into a single repository without losing commit histories in Mac env. 


-------------------------------------------------------------------------------


* This tutorial deals with Mac environment only.  
* For window users, 'https://saintgimp.org/2013/01/22/merging-two-git-repositories-into-one-repository-without-losing-file-history/' will be helpful.


#### 1. Create a new empty repository 'your new repo' where you combine multiple repositories. 
$ git init  
$ git remote add origin 'your new repo URL'  
$ git clone 'your new repo URL'   


#### 2. Add a remote for and fetch 'your old repo a'  
$ git remote add -f old_a 'your old repo a URL'  


#### 3. Merge files from old_a/master into origin/master of 'your new repo'  
$ git merge old_a/master --allow-unrelated-histories   
* You may be required to write the merge message in this step   
* To start to write, hit i
* To terminate editor mode, hit esc and then hit :wq 


#### 4. Move the contents of old_a repo into a subdirectory to prevent conflicts with the other repo merging later on  
$ mkdir 'new directory name for old_a'  
$ git mv _'drag all contents of old repo from your current local repo'_  ./'new directory name for old_a'  


#### 5. Commit the move  
$ git commit -m 'move old_a contents into subdir"  


#### 6. Push all change  
$ git push origin master

* Now you complete copying one of your old repositories into your new repository with all commit history.

#### 7. Repeat step 2 - step 6 to combine other repositories 


