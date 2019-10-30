This tries to document how the EventBus of the TypedStateMachine works.

In a standard class extending `TypedStateMachine\StateMachine` the main method you need to override is:

```php
public function getListeners(): array
```

This method should return an associative array.
The default structure gives an example of the events to listen for:

```php
return [
    StateChange::class => [],
    TransitionSuccess::class => [],
];
```

The key should be the event implementing `TypedStateMachine\IEvent`, and the value should be an array of classes implementing `TypedStateMachines\IListener`.

When a `TypedStateMachine\IEvent` is fired, each `TypedStateMachine\IListener` in the array will be instantiated with no arguments, and have the `handle` function of each called.

### Conditional Event Firing

Should you wish to not fire certain events in a `TypedStateMachine\StateMachine` class, you can override the method
```php
public function shouldFireEvent(IEvent $event): bool
```
This method should return a boolean. If it returns false, the event will not be fired. 