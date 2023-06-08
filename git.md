# 刪除tag
local:  
`git tag -d $(git tag -l "0.0.2*")`

remote:  
`git push origin --delete $(git tag -l "0.0.2*")`