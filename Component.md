# class Component

Abstract class

**Extends: N/A**

**Implements: IBehavior**

The simulator uses a component pattern to make the system easy to expand and debug. The component pattern breaks the behavior of entities/ objects in the simulation into individual units. Using generic functions, we can access these components and their individual fields/methods at any time.

## Fields:

|Accessibility|Type   |Field Name|Description                             |
|-------------|-------|----------|----------------------------------------|
|protected    |Entity |parent    |The entity this component is attached to|

## Unique Methods:

|Accessibility|Return Type   |Method Name |Description                             |
|-------------|--------------|------------|----------------------------------------|
|public       |void          |setParent   |Attaches this component to a new entity |
|public       |void          |removeSelf  |Removes this component from the entity  |
|public       |Component<T>  |getComponent|Returns a component of type specified   |

Other methods inherited by IBehavior.

**Adding/ getting components:**
Components are simply added by calling the addComponent(Component c) method from the base entity. The component can be returned as any applicable type. getComponent()