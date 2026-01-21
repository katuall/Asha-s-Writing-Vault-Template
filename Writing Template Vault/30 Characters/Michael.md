---
aliases:
tags:
  - 
Type: Character
CLevel: Minor
Health: Alive
Age: Adult
Gender: Male
Nationality:
  - Britain
Organizations:
  - Yale
Books:
  - Book 1
  - Book 2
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
> Character Type | `=this.Type`|
> Nationality | `=this.Nationality` |  
> Gender | `=this.Gender`
> Age | `=this.Age`
> Health | `=this.Health`
> ## Relationships
> Type |  Stat |  
> ---|---|  
> Location | `=this.Locations`
> Groups | `=this.Groups`
> Home | `=this.Homebase`

# `=this.file.name`
Homebase:: London

Locations:: [[France]], London

Groups:: Yale Law School

Highlight:: Student at Yale
***
## Appearance
***
## Personality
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
#### Incoming People
```dataview
TABLE Type
FROM [[#]]
WHERE contains(Type,"Character")
```
#### Incoming Groups, Organizations, and Titles
```dataview
TABLE Type 
FROM [[#]]
Where contains(Type,"Group") OR contains(Type,"Mantle") OR contains(Type,"Title")
```
#### Incoming Locations 
```dataview
TABLE Type 
FROM [[#]]
Where contains(Type,"Location")
```
#### Incoming Scenes
##### Book 1 Active Scenes
```dataview
TABLE Type, Book, Chapter, Number
FROM [[#]]
WHERE contains(Type,"Scene") AND contains(Book,"Book 1") AND Active
```
##### Book 2 Active Scenes 
```dataview
TABLE Type, Book, Chapter, Number
FROM [[#]]
WHERE contains(Type,"Scene") AND contains(Book,"Book 2") AND Active
```
##### Inactive or Deleted Scenes 
```dataview
TABLE Type, Book 
FROM [[#]]
WHERE contains(Type,"Scene") AND !Active
```
#### Unsorted Incoming 
```dataview
TABLE Type 
FROM [[#]]
Where contains(Type,null)
```
***
