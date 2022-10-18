**extends Force**
**implements N/A**

## Introduction 

**Spring Force** is a [component](https://github.com/jsutlive/MorphogenesisSimulationV2/wiki/Component) which inherits from Force and applies a spring force to a group of edges assigned to it.

## Fields

|Accessibility|Type   |Field Name       |Description                                                                          |
|-------------|-------|-----------------|-------------------------------------------------------------------------------------|
|public       |float  |constant         |spring constant                                                                      |
|public       |float  |targetLengthRatio|ratio which represent the resting length of the target divided by its original length|

## Methods

## Physics/ Mathematics

The spring equation can be denoted as
*F = -k(l - l<sub>0</sub>)*
Where *F* is the force applied by the spring, *k* is the spring's stiffness constant, *l* is the current length of the spring and *l<sub>0</sub>* is the resting length of the spring.

## Implementation in Model

There are three main variables consistent across all spring variables.
```java
     public float constant;
     public float targetLengthRatio;
     public List<Edge> edges;
```
For elastic forces, targetLengthRatio will always be 1
