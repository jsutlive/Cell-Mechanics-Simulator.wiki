The simulator uses a component pattern to make the system easy to expand and debug. The component pattern breaks the behavior of entities/ objects in the simulation into individual units. Using generic functions, we can access these components and their individual fields/methods at any time.

Components all share the following fields:
**protected MonoBehavior parent**

Components all share the following methods:
**public void setParent(MonoBehavior parent), public void getComponent(Class componentClass), public void awake(), public void start(), public void earlyUpdate(), public void update(), public void lateUpdate(), public void onDestroy()**

**Adding/ getting components:**
Components are simply added by calling the addComponent(Component c) method from the base entity. The component can be returned as any applicable type. getComponent()