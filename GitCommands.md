# Git Commands

Save Username and Email in Config
```
git config --global user.name "username"
git config --global user.email "mail@user.de"
```

Show configuration
```
git config --list
```

Initialize local repository in current directory
```
git init
```

Show status of repository
```
git status
```

Add Files in current dir and Commit with message
```
git add .
git commit -m "My Commit Message"
```

Clone Repository into current dir
```
git clone https://github.com/LadyKerr/GitGoing.git
```

* Create new Branch and switch to it
* switch to branch
* show branches
```
git checkout -b branchname
git switch branchname
git branch
```

Show last changes
```
git show
```

Delete branch locally and remotely
```
git branch -d branchname
git push --delete origin branchname
```
