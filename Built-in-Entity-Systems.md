Ashley comes with a few Entity Systems that will spare you from typing boilerplate code.

### IteratingSystem

Most of the time, you will only need to iterate over a family of entities. In that case you can just extend the [`IteratingSystem`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/systems/IteratingSystem.html) class and override its `processEntity()` method instead.

```java
public class MovementSystem extends IteratingSystem {
	private ComponentMapper<PositionComponent> pm = ComponentMapper.getFor(PositionComponent.class);
	private ComponentMapper<VelocityComponent> vm = ComponentMapper.getFor(VelocityComponent.class);

	public MovementSystem() {
		super(Family.getFor(PositionComponent.class, VelocityComponent.class));
	}

	public void processEntity(Entity entity, float deltaTime) {
		PositionComponent position = pm.get(entity);
		VelocityComponent velocity = vm.get(entity);
		
		position.x += velocity.x * deltaTime;
		position.y += velocity.y * deltaTime;
	}
}
```

### IntervalSystem

Sometimes you might want to make a system not run every tick, but at constant intervals. Rather than messing about with `setProcessing()` you can extend the [`IntervalSystem`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/systems/IntervalSystem.html) class and implement its `updateInterval(float)` method.

```java
public class MovementSystem extends IntervalSystem {
	private ComponentMapper<PositionComponent> pm = ComponentMapper.getFor(PositionComponent.class);
	private ComponentMapper<VelocityComponent> vm = ComponentMapper.getFor(VelocityComponent.class);
	ImmutableArray<Entity> entities;

	@Override
	public void addedToEngine(Engine engine) {
		entities = engine.getEntitiesFor(Family.getFor(PositionComponent.class, VelocityComponent.class));
	}

	protected void updateInterval(float deltaTime) {
		PositionComponent position = pm.get(entity);
		VelocityComponent velocity = vm.get(entity);
		
		position.x += velocity.x * deltaTime;
		position.y += velocity.y * deltaTime;
	}
}
```

### IntervalIteratingSystem

It is also possible to have the best of both worlds (`IteratingSystem` and `IntervalSystem`) thanks to [`IntervalIteratingSystem`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/systems/IntervalIteratingSystem.html). In this case, you will need to implement its `processEntity(Entity)` method.