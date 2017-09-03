All `Relay` classes derive from `RelayBase` and have identical functionality apart from the number of arguments listeners take. `Relay` uses `System.Action` as the delegate type, and is therefore limited to zero to four arguments. The type `TDelegate` in the API reference is `Action`, `Action<T>`, `Action<T,U>`, `Action<T,U,V>`, or `Action<T,U,V,W>`.

`Relay`s must be instantiated like any other class before use.

### Properties
`uint listenerCount`
Returns the number of persistent delegates listening to this instance.

`uint oneTimeListenerCount`
Returns the number of one-time delegates listening to this instance.

### Methods
`bool Contains(TDelegate listener)`
Is this delegate already a persistent listener?
Does NOT query one-time listeners.