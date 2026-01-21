---
aliases: French
tags:
 - Nation
Type: Location
Books:  
 - Book 1 
 - Book 2
Setting: Placeholder Setting
---
# `=this.file.name`
***
## Summary
Parent:: [[Europe]]

Groups:: 

Highlight:: 
***
## Map
```leaflet
id: Placeholder
image: [[MapPlaceholder.png]]
height: 800px 
width: 500px
lat: 50 
long: 50 
minZoom: 1 
maxZoom: 10 
defaultZoom: 8 
unit: meters 
scale: 1 
darkMode: false 
```
***
## Description
### Leaders 
***
## Notes
- 

***
## Locations within `=this.file.name`
```dataview
TABLE tags, Parent, Description
FROM "20 Worldbuilding/22 Locations/Earth/France"
WHERE contains(Type,"Location") AND file.name!= this.file.name
SORT Parent  ASC
```
***
## Characters calling `=this.file.name` Home
```dataview
TABLE Age, Gender, Race, Locations as Location, tags as Tags
WHERE contains(Nationality,"France") AND contains(Type,"Character")
SORT name  ASC
```

## Groups within `=this.file.name`
```dataview
TABLE tags as Tags, Leader as Leaders, Allegiances, Description
WHERE (contains(Locations,[[France]]) OR contains(Homebase,[[France]]))  AND contains(Type,"Group")
SORT Allegiances  ASC
```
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

