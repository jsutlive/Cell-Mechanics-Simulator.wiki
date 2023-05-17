# Interface IEvent

Functional Interface

## Introduction

This interface is used for managing aspects of the event system. This is a C#-style event handler system (with IEvent), ported to Java. It is a slightly altered script from Danilow's [C# Like Event Handlers Pattern in Java](https://www.codeproject.com/Tips/1178828/Csharp-Like-Event-Handlers-Pattern-in-Java). This is a [functional interface](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html), which in this context is used to enable it to work with the generic class [EventHandler](https://github.com/jsutlive/Cell-Mechanics-Simulator/wiki/EventHandler).

## Methods

Note all interface methods are considered to be public

|Return Type   |Method Name         |Description                             |
|--------------|--------------------|----------------------------------------|
|void          |invoke              |all subscribed methods are called. See [EventHandler](https://github.com/jsutlive/Cell-Mechanics-Simulator/wiki/EventHandler) for details.|
