# IRelayLink
`IRelayLink` is a wrapper for a `Relay`, giving access to all functionality except `Dispatch`. 

Each `IRelayLink` method/property simply passes through to the referenced `Relay`, but that reference is kept private. This is useful for enforcing `event`-like encapsulation; i.e. allowing calling code to add/remove listeners, but allowing only the Relay's owner to call `Dispatch`.

`Relay` types have a property `link` which lazily (and once only per instance) instantiates and returns an appropriate `IRelayLink` wrapper. This can be thought of a bit like `List<T>.AsReadOnly()`. It's not recommended to create an IRelayLink any other way.

All `Relay` classes and `RelayLink` classes implement the `IRelayLink` interface so that calling code can equally accept either.

## Example Usage
```C#
private Relay<int> _onMyEvent = new Relay<int>();
public IRelayLink<int> onMyEvent {get {return _onMyEvent.link;}}
```

# IRelayBinding [*binding* branch]
`Relay.BindListener()` adds a listener (exactly the same as AddListener) but also returns an IRelayBinding object which allows simple enabling/disabling of a listener on a `Relay`.

Calling `Enabled(true)` adds the listener to the bound `Relay` and `Enabled(false)` removes it. This is convenient for situations where regular toggling of a listener is desired without having to keep a reference to the `Relay`.

## API Reference
**`bool enabled`**  
Is the listener currently subscribed to the `Relay`?

**`bool allowDuplicates`**  
If false, calling `Enable(true)` will fail if the listener has already been added to the bound `Relay` *elsewhere*. Note that `Enable` will always fail (returning false) if trying to enable an already-enabled binding or vice versa.

**`bool relayExists`**  
Checks if the bound Relay is null.

**`uint listenerCount`**  
How many persistent listeners does the bound Relay currently have?

**`bool Enable(bool enable)`**  
Enable or disable the listener on the bound Relay. Will fail (returning false) if trying to enable an already-enabled binding or vice versa.