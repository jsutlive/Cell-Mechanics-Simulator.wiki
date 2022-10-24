# Interface IBehavior

## Introduction

This interface is used for controlling objects that exhibit behaviors in the physics loop

## Methods

Note all interface methods are considered to be public

|Return Type   |Method Name         |Description                             |
|--------------|--------------------|----------------------------------------|
|void          |awake               |initialize variables (on object construction)|
|void          |start               | initialize variables                   |
|void          |update              |perform tasks every physics loop iteration|
|void          |lateUpdate          |perform tasks every physics loop iteration, after all update tasks|
|void          |earlyUpdate         |perform tasks every physics loop iteration, before all update tasks|
|void          |onDestroy           |perform just prior to this object's removal|
|void          |onValidate          |organize variables needed to ensure errors not thrown here|