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
|void          |awake               |initialize variables (on object construction)|
|void          |start               |called once at the start of the simulation                 |
|void          |update              |perform tasks every physics loop iteration|
|void          |lateUpdate          |perform tasks every physics loop iteration, after all update tasks|
|void          |earlyUpdate         |perform tasks every physics loop iteration, before all update tasks|
|void          |onDestroy           |perform just prior to this object's removal|
|void          |onValidate          |called after an object is updated externally (e.g., GUI) or after initial creation|