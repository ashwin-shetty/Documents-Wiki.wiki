### Content
#### Setup
* [1. Global setup](#git-global-setup)
* [2. Create a new repository](#create-a-new-repository)
* [3. Push an existing folder](#push-an-existing-folder)
* [4. Push an existing repository](#push-an-existing-git-repository)

#### Basic Command
* [1. List all branch](#list-all-branch)
* [2. Checkout branch from remote](#checkout-branch-from-remote)
* [3. Checkout and Switch to Local Branch](#checkout-and-switch-to-local-branch)
* [4. Delete Local Branch](#delete-local-branch) 

#### Miscellaneous Commands
* [1. Add multiple file](#add-multiple-file)
* [2. Reset Single file](#reset-single-file)
* [3. Undo/Reset Git Add](#undoreset-git-add)
* [4. Change commit message](#change-commit-message)
* [5. Viewing unpushed Git commits](#viewing-unpushed-git-commits)
* [6. Delete a file](#delete-a-file)



#### Git global setup
```ssh
git config --global user.name "ashwin shetty"
git config --global user.email "ashwin.shetty@hotmail.com"
# Test
git config --list
```

#### Create a new repository
```ssh
git clone https://github.com/ashwin-shetty/***.git
cd my-first-project
touch README.md
git add README.md
git commit -m "add README"
git push -u origin master
```

#### Push an existing folder
```sh
cd existing_folder
git init
git remote add origin https://github.com/ashwin-shetty/***.git
git add .
git commit -m "Initial commit"
git push -u origin master
```

#### Push an existing Git repository
```ssh
cd existing_repo
git remote rename origin old-origin
git remote add origin https://github.com/ashwin-shetty/***.git
git push -u origin --all
git push -u origin --tags
```
#### List all branch 
```sh
# To see local branches
git branch
# To see remote branches
git branch -r
# To see all local and remote branches
git branch -a
```

#### Checkout branch from remote 
```sh
git checkout --track origin/release/v-1.0.0
```

#### Checkout and Switch to Local Branch 
```sh
git checkout master
```
#### Delete Local Branch 
```sh
git branch -d release/march-2021
```


#### Add multiple file 
```sh
git add index.txt index2.txt index3.txt
```

#### Undo/Reset Git Add
```sh 
-- all file
git reset 

-- single file
git reset index.html
```


#### Reset single file
```sh
git checkout HEAD -- index.txt
```

#### Change commit message 
```ssh
git commit --amend -m "New commit message."
```

#### Viewing unpushed Git commits
```ssh
# Shows all unpushed commits 
git log origin/master..HEAD

# Shows all unpushed commits with differences.  
git diff origin/master..HEAD
```

#### Delete a file
```sh
git rm file1.txt
git commit -m "remove file1.txt"
```