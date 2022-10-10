# Research and Assignments

#### List of 


| Weeks | Worked On | Used Links | Duration |
|--|--|--|--|
| 1. Week | Git, Github, Wiki, Wikidata, Issues  | https://www.youtube.com/playlist?list=PLPrHLaayVkhnNstGIzQcxxnj6VYvsHBHy | 4 hours |
## First Week Assignments

### What is Github?

> <p>GitHub is a cloud-based service that hosts a version control system (VCS) called Git. It allows developers to collaborate and make changes on collaborative projects while tracking their progress in detail.</p>
> <p>Git offers feature branches, unlike centralized version control systems. This means that every software engineer on the team can dedicate a feature branch that provides an isolated local repository to make changes to the code.Feature branches do not affect the master branch where the original project code is located. Once the changes are made and the updated code is ready, the feature branch can be merged into the master branch, this way the changes made to the project become active.</p>
> <p> If Git is the heart of GitHub, the Hub is its soul. The hub on GitHub is what turns the command line, like Git, into the largest social network for developers. Apart from contributing to a specific project, GitHub provides its users with the opportunity to socialize with like-minded people. You can follow people and watch what they do or who they connect with. </p>

#### Simple GIT Commands  
* git config 

One of the most used git commands, email, username and file format etc. git config, which can be used to set user-specific configuration values such as the preferred algorithm for For example, the following command can be used to set up email:
```
  git config --global user.email sam@google.com
```

* git init 

This command is used to create a new GIT directory. Sample:
```
  git init
```

* git add 

The git add command can be used to add files to the directory. For example, the following command will index a file named temp.txt located in the local directory:
```
  git add temp.txt
```

* git clones 

The git clone command is used for directory checking purposes.
If the directory is located on a remote server, use:
```
 git clone alex@93.188.160.58:/path/to/repository
```
Otherwise, if a local directory doesn't want to be copied, use:
```
 git clone /path/to/repository
```

* git commit 

The git commit command is used to commit changes to the head. Note that not all committed changes will go to the remote directory. Use of:
```
  git commit –m “Commit message for app”
```

* git status 

The git status command displays a list of files that have not yet been added or that have been changed along with the committed files. Use of:
```
  git status
```

* git push 

git push is another of the most used basic GIT commands. With a simple push, it pushes the changes made to the master branch of the remote directory associated with the working directory. For example:
```
  git push origin master
```

* git checkout 

The git checkout command is used to create or switch branches. For example, the following creates a new branch and switches to it:
```
  command git checkout -b
```
To switch from one branch to another, use:
```
  git checkout
```

* git remote 

The git remote command allows a user to connect to a remote directory. The following command lists currently configured remote directories:
```
  git remote –v
```
This command also allows the user to mount the local directory to a remote directory:
```
  git remote add origin
```

* git branch 

The git branch command can be used to list, create or delete branches. To list all branches found in the directory, use:
```
  git branch
```
To delete a branch:
```
  git branch –d
```

* git pull 

The pull command is used to merge all the changes found in the remote repository into the local working directory. Use of:
```
  git pull
```

* git merge 

The git merge command is used to merge a branch into the active branch. Use of:
```
  git merge
```