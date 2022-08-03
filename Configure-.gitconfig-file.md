## Using Git Documentation
*You will need to create a `.gitconfig` file in your user home directory.  Follow the link below to take you to the Git page with the commands.*  

[First Time Git configuration setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

## Add manually:
*You could also manually create the file in your User directory and then add the configuration settings manually.* 
run `touch .gitconfig` in your User directory and open in IDE

Then add the following:
```
[user]
  name = <yourNameHere>
  email = <yourEmailHere>@tsco.org
[merge]
  ff = false
[rerere]
  enabled = true
[push]
  default = current
[pull]
  rebase = true
[remote "origin"]
  prune = true
[core]
  editor = code -w
  excludesfile = /Users/<yourNameHere>/.gitignore_global
[alias]
  logline = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
[commit]
  template = /Users/<yourNameHere>/.stCommitMsg
[pager]
  branch = false
  log = false
```