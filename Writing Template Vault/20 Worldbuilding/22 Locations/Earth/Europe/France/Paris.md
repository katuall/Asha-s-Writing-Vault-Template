---
aliases:
tags:
  - Municipality
  - Capital
Type: Location
Books:
  - Book 1
  - Book 2
Setting: Placeholder Setting
---
# `=this.file.name`
***
## Summary
Parent:: [[France]]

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
***
## Layout

***
## Locations within `=this.file.name`
```dataview
TABLE tags, Parent, Description
FROM "20 Worldbuilding/22 Locations/Earth/Europe/Paris"
WHERE contains(Type,"Location") AND file.name!=this.file.name
SORT Parent  ASC
```
***
## Characters calling `=this.file.name` Home
```dataview
TABLE Age, Gender, Nationality, Locations as Location, tags as Tags
WHERE (contains(Locations,[[Paris]]) OR contains(Homebase,[[Paris]]))  AND contains(Type,"Character")
SORT name  ASC
```

## Groups within `=this.file.name`
```dataview
TABLE tags as Tags, Leader as Leaders, Allegiances, Description
WHERE contains(Homebase,[[Paris]])  AND contains(Type,"Group")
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