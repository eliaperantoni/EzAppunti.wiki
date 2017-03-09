# Git cheatsheet

### Moving across branches or commits:  
`$ git checkout <branch name>`  
`$ git checkout <commit hash>`  
`$ git checkout HEAD^`  
`$ git checkout HEAD~<offset>`  
`$ git checkout <branch name>^`  
`$ git checkout <branch name>~<offset>`  

### Pulling:  
`$ git pull`  
`$ git pull origin <branch name>`  
`$ git pull --all`  


### Staging changes:  
`$ git add .`  
`$ git add <file name>`

### Committing:    
`$ git commit`  
`$ git commit -m "<message>"`


### Pushing:    
`$ git push`  
`$ git push origin <branch name>`


### Branching:  
`$ git branch <branch name>`  
`$ git branch -d <branch name>`  
`$ git branch -f <branch name> <branch name>`  
`$ git merge <base branch> <branch name>`  
`$ git rebase <base branch> <branch name>`  