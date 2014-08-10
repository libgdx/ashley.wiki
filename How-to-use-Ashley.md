One of Ashley's main advantages is its clean API, which makes it easy to use the right way and hard to break it. Let us take a look at how to use it, step by step.

First, make sure you understand what an [[Entity System|About Entity Systems]] is.

### Engine

The [`Engine`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/core/Engine.html) class is the center of the framework. Typically, you would have only one instance per application.

```java
Engine engine = new Engine();
```

You will learn more about the operations you can do with `Engine` throughout this article.

### Entity

In Ashley, [entities](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/core/Entity.html) are simple bags of components grouped under a unique identifier.

```java
Entity entity = new Entity();
int index = entity.getIndex();
```

Entities need to be explicitly added to the engine so as to be processed by systems.

```java
engine.addEntity(entity);
```

Removing entities from the engine is rather simple.

```java
engine.removeEntity(entity);
```

### Component

[Components](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/core/Component.html) are meant to be data bags and nothing more. All logic should be placed in entity systems. To define a new component, you only need to extend the Component abstract class.

In the following example we define two components: `PositionComponent` and `VelocityComponent`.

```java
public class PositionComponent extends Component {
	public float x = 0.0f;
	public float y = 0.0f;
}

public class VelocityComponent extends Component {
	public float x = 0.0f;
	public float y = 0.0f;
}
```

The collection of components an entity has will determine its behaviour. Adding components to an entity is dead easy. However, mind that Entities can only hold one component instance of each class. So, if you try to add two instances of the same class, the second one will replace the old one.

```java
entity.add(new PositionComponent());
entity.add(new MovementComponent());
```

You can remove components from entities any time.

```java
entity.remove(PositionComponent.class);
entity.removeAll();
```

In order to retrieve specific components from an entity, you need to use a `ComponentMapper` object. Nevertheless, you can still get them all at once by doing.

```java
ImmutableArray<Component> components = entity.getComponents();
```

The [`ImmutableArray`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/utils/ImmutableArray.html) class lets you access the contents of the underlying array but it disallows any modifications to the actual array. You can iterate over the components and even modify them. However, it is impossible to remove or add new components this way.

```java
ImmutableArray<Component> components = entity.getComponents();
```

Here is an example of how you can iterate over an `ImmutableArray<Component`>.

```java
for (int i = 0; int < components.size(); ++i) {
	Component c = components.get(i);
	
	...
}
```

### ComponentMapper

The [`ComponentMapper`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/core/ComponentMapper.html) class offers lightning fast component retrieval from entities. You should have one instance per component class you need access to. Conveniently, you can use the same instance to access the same component type for different entities.

```java
ComponentMapper<PositionComponent> pm = ComponentMapper.getFor(PositionComponent.class);
ComponentMapper<VelocityComponent> vm = ComponentMapper.getFor(VelocityComponent.class);

...

PositionComponent position = pm.get(entity);
VelocityComponent velocity = vm .get(entity);
```

### Families



### Entity Systems

So far, we have only defined data for our entities using components. We need to place entity processing logic somewhere and that is inside [`EntitySystem`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/core/EntitySystem.html) derived classes.

These are the methods you can override.

```java
public abstract class EntitySystem {
	public EntitySystem();
	public EntitySystem(int priority);
	public void addedToEngine(Engine engine);
	public void removedFromEngine(Engine engine);
	public void update(float deltaTime);
    public boolean checkProcessing();
}
```

Entity Systems process entities that have a specific set of components, that is, a [`Family`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/core/Family.html) of components.

The `Engine` has a collection of `EntitySystem` objects that get updated every frame in priority order.

### Entity events



### Updating the engine