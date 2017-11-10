# RelayLink
`Relay` includes an additional family of classes - `RelayLink`. A `RelayLink` is a wrapper for a `Relay`, giving access to all functionality except `Dispatch`. 

Each `RelayLink` method/property simply passes through to the referenced `Relay`, but that reference is kept private. This is useful for enforcing `event`-like encapsulation; i.e. allowing calling code to add/remove listeners, but allowing only the Relay's owner to call `Dispatch`.

`Relay` types have a property `link` which lazily (and once only per instance) instantiates and returns an appropriate `RelayLink` wrapper (as an `IRelayLink` - see below). This can be thought of a bit like `List<T>.AsReadOnly()`. This is the recommended way to create a `RelayLink`.

## IRelayLink
All `Relay` classes and `RelayLink` classes implement the associated `IRelayLink` interface so that calling code can equally accept either.

## Example Usage
```
private Relay<int> _onMyEvent = new Relay<int>();
public IRelayLink<int> onMyEvent {get {return _onMyEvent.link;}}
```