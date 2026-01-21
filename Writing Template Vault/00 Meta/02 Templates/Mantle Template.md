---
aliases:
tags:
- 
Type: Mantle
Organizations: 
Status: 
Books: 
 - 
Setting: Tiros
---
> [!infobox]+
> # `=this.file.name`
> 
> ![[ImagePlaceholder.png|150]] 
> ## Highlight
> `=this.Highlight`
> ## Summary  
> Type |  Stat |  
> ---|---|  
> Type | `=this.Type`|
> Status | `=this.Status` |  
> ## Relationships
> Type |  Stat |  
> ---|---|  
> Groups | `=this.Groups`|
> Bearer | `=this.Bearer`|


# `=this.file.name`
Groups:: 

Bearer:: 

Highlight:: 
***
## Appearance
***
## Abilities
***
## Former Bearers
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
Where contains(Type,"Character") OR contains(Type,"Group") OR contains(Type,"Location") OR contains(Type,"Event") OR contains(Type,"Scene") OR contains(Type,null)
```