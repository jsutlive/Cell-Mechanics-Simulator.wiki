# Interface IRender

## Introduction

This interface is used for providing a mechanism to provide a rendering of the physics objects to the screen during the render loop.

## Variables

|Type                 |Variable Name       |Description                             |
|---------------------|--------------------|----------------------------------------|
|EventHandler<IRender>|onRendererAdded     |called in the add method, used to add renderer reference to render system  |
|EventHandler<IRender>|onRendererRemoved   |called in the remove method, used to remove renderer reference from the render system|

## Methods

Note all interface methods are considered to be public

|Return Type   |Method Name         |Description                             |
|--------------|--------------------|----------------------------------------|
|void          |add                 |add this to object pool of render system|
|void          |remove              |remove from object pool of render system|
|void          |render              |paint object to a Graphics object       |
|void          |drawLine            |draw a line to the screen given a start point (vector), end point (vector), graphics object, and (optional) color 
|void          |drawPolygon         |draw a polygon to the screen given a list of points(vectors) (in clockwise order), graphics object, and (optional) color
|void          |drawCircle          |draw a circle to the screen from a given center vector, radius, graphics object, and (optional) color