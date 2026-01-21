---
aliases:
tags:
 - Continent
Type: Location
Books: 
 - Book 1 
 - Book 2
Setting: Placeholder Setting
---
# `=this.file.name`
Parent:: 
***
## Description

***
## Notes


***
## Connections
### Outgoing
```dataview
TABLE Type
FROM outgoing([[#]])
```
### Incoming
```dataview
TABLE Type
FROM [[#]]
Where contains(Type,"Character") OR contains(Type,"Group") OR contains(Type,"Location") OR contains(Type,"Scene") OR contains(Type,null)
```