# Event Handling
## Events
Events are created by extending the class `testing.lwjgl.event.event.Event`, and having instance variables, a default constructor, an initializing constructor and getters (maybe setters as well but probably not).

## Event Handlers
Event handlers are created by creating a class and having functions which take in a single parameter that extends `testing.lwjgl.event.events.Event` and has the annotation `testing.lwjgl.event.EventSubscription`, everything to handle the event is done inside of these functions. Handlers are registered in `testing.lwjgl.event.EventBus` by calling `testing.lwjgl.reference.Game`.`EVENT_BUS#register(Object obj)`.