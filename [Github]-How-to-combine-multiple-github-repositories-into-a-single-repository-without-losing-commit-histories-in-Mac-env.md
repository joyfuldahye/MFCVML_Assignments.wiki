
**Note that** The main logic of this tutorial is a contribution of the post 'https://saintgimp.org/2013/01/22/merging-two-git-repositories-into-one-repository-without-losing-file-history/'.

# How to combine multiple github repositories into a single repository without losing commit histories in Mac env. 
* This tutorial deals with Mac environment only.  
* For window users, 'https://saintgimp.org/2013/01/22/merging-two-git-repositories-into-one-repository-without-losing-file-history/' will be helpful.



#### 1. Create a new empty repository 'your new repo'. 
yournewlocal$ git init. 
yournewlocal$ git remote add origin <your new repo URL> 
yournewlocal$ git clone <your new repo URL>   


#### 2. Add a remote for and fetch 'your old repo a'  
yournewlocal$ git remote add -f old_a <your old repo a URL>  


#### 3. Merge files from old_a/master into origin/master of 'your new repo'  
yournewlocal$ git merge old_a/master --allow-unrelated-histories   


#### 4. Move the contents of old_a repo into a subdirectory to prevent conflicts with the other repo merging later on  
yournewlocal$ mkdir <new directory name for old_a>  
yournewlocal$ git mv <drag all contents which are created in your> ./<new directory name for old_a>  


#### 5. Commit the move  
yournewlocal$ git commit -m "move old_a contents into subdir"  


#### 6. Push all change  
yournewlocal$ git push origin master

* Now you complete copying one of your old repositories into your new repository with all commit history.

#### 7. Repeat step 2 - step 6 to combine other repositories 



