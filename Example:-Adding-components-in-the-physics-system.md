Here we have an Entity in which we add a CellMesh component. We add this component during the awake() call, when the object is initialized.


```
@Override
void awake(){
     addComponent(new CellMesh());
}
```


It is typically better to add physics components in the start method, which is called after the awake method. This ensures that key components such as the mesh and renderer are in place prior to the addition of any components that might need to reference these.
```
@Override
void start(){
     addComponent(new ElasticForce());
}
```

Here in another method in the entity, we can access a component by calling the getComponent(Class<T> component) method, where T is a subclass of component.
```
void foo(){
     CellMesh mesh = getComponent(CellMesh.class());
}
```

Remove a component by calling the removeComponent(Class<T> componentClass) method.
```
void bar(){     
     removeComponent(ElasticForce.class)
}
```