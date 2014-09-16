Ashley comes with a few Entity Systems that will spare you from typing boilerplate code.

### IteratingSystem

Most of the time, you will only need to iterate over a family of entities. In that case you can just extend the [`IteratingSystem`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/systems/IteratingSystem.html) class and override its `processEntity()` method instead.

```java
public class MovementSystem extends IteratingSystem {
	private ComponentMapper<PositionComponent> pm = ComponentMapper.getFor(PositionComponent.class);
	private ComponentMapper<VelocityComponent> vm = ComponentMapper.getFor(VelocityComponent.class);

	public MovementSystem() {
		super(Family.getFor(PositionComponent.class, VelocityComponent.class))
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

Sometimes you might want to make a system not run every tick but after a specified amount of time. Rather than messing about with `setProcessing()` you might want to extend the [`IntervalSystem`](http://libgdx.badlogicgames.com/ashley/docs/com/badlogic/ashley/systems/IntervalSystem.html) class and implement its `updateInterval(float)` method.


### IntervalIteratingSystem