---
aliases:
tags:
 - 
Type: Location
Books: 
 - 
Setting: Tiros
---
# `=this.file.name`
Parent:: 
***
## Description

***
## Notes 
- 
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