## Adding components in the awake method (mesh, renderer)

Here we have an Entity in which we add a CellMesh component. We add this component during the awake() call, when the object is initialized.


```java
@Override
void awake(){
     addComponent(new CellMesh());
}
```

## Adding components in the start method (physics)

It is typically better to add physics components in the start method, which is called after the awake method. This ensures that key components such as the mesh and renderer are in place prior to the addition of any components that might need to reference these.
```java
@Override
void start(){
     addComponent(new ElasticForce());
}
```

## Getting components

Here in another method in the entity, we can access a component by calling the getComponent(Class<T> component) method, where T is a subclass of component.
```java
void foo(){
     CellMesh mesh = getComponent(CellMesh.class());
}
```

## Removing components

Remove a component by calling the removeComponent(Class<T> componentClass) method.
```java
void bar(){     
     removeComponent(ElasticForce.class)
}
```