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