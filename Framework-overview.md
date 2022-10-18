Ashley offers a very simple and easy to understand API. Here is an UML class diagram that will help you understand Ashley's architecture.

![](http://i.imgur.com/BCNKl0f.png)

* **[Entity](http://javadoc.io/static/com.badlogicgames.ashley/ashley/1.7.4/com/badlogic/ashley/core/Entity.html)**: simple containers of components.
* **[Component](https://javadoc.io/static/com.badlogicgames.ashley/ashley/1.7.4/com/badlogic/ashley/core/Component.html)**: interface for your game Components to implement, they are supposed to be bags of data with no logic whatsoever.
* **[ComponentMapper](https://javadoc.io/static/com.badlogicgames.ashley/ashley/1.7.4/com/badlogic/ashley/core/ComponentMapper.html)**: provides super fast component retrieval of entities.
* **[Family](https://javadoc.io/static/com.badlogicgames.ashley/ashley/1.7.4/com/badlogic/ashley/core/Family.html)**: used to represent a set of entities with a specific collection of components.
* **[Engine](https://javadoc.io/static/com.badlogicgames.ashley/ashley/1.7.4/com/badlogic/ashley/core/Engine.html)**: main class of the framework, manages all entities, systems and listeners.
* **[EntitySystem](https://javadoc.io/static/com.badlogicgames.ashley/ashley/1.7.4/com/badlogic/ashley/core/EntitySystem.html)**: allows you to implement game logic that may operate on entities of a given family.
* **[EntityListener](https://javadoc.io/static/com.badlogicgames.ashley/ashley/1.7.4/com/badlogic/ashley/core/EntityListener.html)**: can be used to be notified of entity related events.
