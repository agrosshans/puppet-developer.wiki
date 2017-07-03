Welcome to the puppet-developer wiki!


first go in GitHub and Create a new repository called "puppet-developer"


> Aureliens-MacBook-Pro:~ grosshaa$ pwd           
> /Users/grosshaa           
           
           
> Aureliens-MacBook-Pro:~ grosshaa$ git@github.com:agrosshans/puppet-developer.git           
> Aureliens-MacBook-Pro:~ grosshaa$ git clone git@github.com:agrosshans/puppet-developer.git           
> Cloning into 'puppet-developer'...           
> remote: Counting objects: 3, done.           
> remote: Compressing objects: 100% (2/2), done.           
> remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0           
> Receiving objects: 100% (3/3), done.           
           
           
> Aureliens-MacBook-Pro:~ grosshaa$ cd puppet-developer/           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ ls           
> README.md           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git status           
> On branch master           
> Your branch is up-to-date with 'origin/master'.           
> nothing to commit, working tree clean           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git checkout -b initial-config           
> Switched to a new branch 'initial-config'           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ ls -tlr           
> total 8           
> -rw-r--r--  1 grosshaa  staff  58 Jul  3 16:00 README.md           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ cat README.md            
> # puppet-developer           
> Repository for tracking puppet lessons           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ pwd           
> /Users/grosshaa/puppet-developer           
           
           
modify README.md           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ vi README.md            
           
           
create .gitignore           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ cat .gitignore           
.DS_store           
.vagrant           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ ls -la           
> total 16           
> drwxr-xr-x   5 grosshaa  staff   170 Jul  3 16:01 .           
> drwxr-xr-x+ 47 grosshaa  staff  1598 Jul  3 16:01 ..           
> drwxr-xr-x  12 grosshaa  staff   408 Jul  3 16:00 .git           
> -rw-r--r--   1 grosshaa  staff    19 Jul  3 16:01 .gitignore           
> -rw-r--r--   1 grosshaa  staff    58 Jul  3 16:00 README.md           
           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git status           
> On branch initial-config           
> Untracked files:           
>   (use "git add <file>..." to include in what will be committed)           
>            
> 	.gitignore           
           
           
> nothing added to commit but untracked files present (use "git add" to track)           
           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ vi README.md            
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git status           
> On branch initial-config           
> Changes not staged for commit:           
>   (use "git add <file>..." to update what will be committed)           
>   (use "git checkout -- <file>..." to discard changes in working directory)           
>            
> 	modified:   README.md           
           
>            
> Untracked files:           
>   (use "git add <file>..." to include in what will be committed)           
>            
> 	.gitignore           
           
           
> no changes added to commit (use "git add" and/or "git commit -a")           
           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git add -A           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git status           
> On branch initial-config           
> Changes to be committed:           
>   (use "git reset HEAD <file>..." to unstage)           
>            
> 	new file:   .gitignore           
> 	modified:   README.md           
           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git commit -m "Initial commit"           
> [initial-config a20ea53] Initial commit           
>  2 files changed, 3 insertions(+), 1 deletion(-)           
>  create mode 100644 .gitignore           
           
           
> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git push origin initial-config           
> Counting objects: 4, done.           
> Delta compression using up to 4 threads.           
> Compressing objects: 100% (3/3), done.           
> Writing objects: 100% (4/4), 336 bytes | 0 bytes/s, done.           
> Total 4 (delta 1), reused 0 (delta 0)           
> remote: Resolving deltas: 100% (1/1), completed with 1 local object.           
> To github.com:agrosshans/puppet-developer.git           
>  * [new branch]      initial-config -> initial-config           
           
           
at this stage you should be able to see your commit from GitHub. Review it and merge it and finally delete the branch.

back to your local computer you can now perform a checkout

> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git checkout master          
> Switched to branch 'master'             
> Your branch is up-to-date with 'origin/master'.         


> Aureliens-MacBook-Pro:puppet-developer grosshaa$ git pull         
> remote: Counting objects: 1, done.         
> remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0         
> Unpacking objects: 100% (1/1), done.         
> From github.com:agrosshans/puppet-developer         
>    12ad26e..de50a3d  master     -> origin/master         
> Updating 12ad26e..de50a3d         
> Fast-forward         
>  .gitignore | 2 ++         
>  README.md  | 2 +-         
>  2 files changed, 3 insertions(+), 1 deletion(-)         
>  create mode 100644 .gitignore         
