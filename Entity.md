# Class Entity

Abstract class

**extends N/A**

**implements [IBehavior](https://github.com/jsutlive/MorphogenesisSimulationV2/wiki/IBehavior)**

## Introduction 

**Entity** is a the base class for all simulation objects which receive updates during the physics system. It typically contains references to IRigidbodies (Nodes, Edges, e.g.) which carry out the actions of changing the position of the object. 

## Fields

|Accessibility |Type   |Field Name       |Description                                                                          |
|--------------|-------|-----------------|-------------------------------------------------------------------------------------|
|private,static|int    |_ID_COUNTER      |used to keep track of what the next ID number should be when building entities       |
|private       |int    |uniqueID         |ID of this entity                                                                    |
|private       |List<Component>|components|components that reference this entity and perform tasks during physics loop         |
|private       |Tag    |tag              |can be used to identify "special" entities, such as the overall model, etc.

## Methods

|Accessibility|Return Type   |Method Name         |Description                             |
|-------------|--------------|--------------------|----------------------------------------|
|public,static|Entity (T)    |createObject        |creates an Entity of a specific inheriting class. Overflow provides option to add an initial component|
|public,static|void          |resetGlobalID       |sets _ID_COUNTER to 0                   |
|public,static|void          |setGlobalID         |sets uniqueID equal to _ID_COUNTER, increases value of _ID_COUNTER by 1|
|public       |int           |getStateID          |returns uniqueID                        |
|public       |Tag           |getTag              |returns a tag if one is assigned, null otherwise|
|public       |void          |addTag              |adds a tag to this entity               |
|public       |void          |destroy             |removes object from physics/ render system and performs onDestroy() actions in all components|
|public       |Component (T) |addComponent        |adds a component to the entity          |
|public       |Component (T) |getComponent        |returns first available component of the requested type|
|public       |List<Component>|getComponents      |returns all components|
|public       |void          |removeComponent     |remove component from entity

## Entity-Component System

### Introduction

Entities perform actions by having components attached to them. This method makes code much more legible and makes it easier to isolate problems in the system.


