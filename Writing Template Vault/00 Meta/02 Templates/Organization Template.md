---
aliases: 
tags:
 - 
Type: Group
Book: 
 - 
Setting: Tiros
---
> [!infobox]+
> # `=this.file.name`
> ![[ImagePlaceholder.png|150]]  
> ## Basic Information  
> Type |  Stat |  
> ---|---|  
> Base of Operations| `=this.Homebase`|
> ## Relationships
> Type | Stat |
> ---|---|
> Allegiances | `=this.Allegiances`
> ## Members
> ```dataview
> Table  Race, Gender
> Where contains(Organizations,"PLACEHOLDER") AND contains(Type,"Character") 
> ```

# `=this.file.name`
## Overview
Homebase:: 

Allegiances::

Leader::

Description:: 

***
## Description

***
## Goals and Responsibilities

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
Where contains(Type,"Character") OR contains(Type,"Group") OR contains(Type,"Location") OR contains(Type,"Event") OR contains(Type,"Scene") OR contains(Type,null)
```
