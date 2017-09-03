All `Relay` classes derive from `RelayBase` and have identical functionality apart from the number of arguments listeners take. `Relay` uses `System.Action` as the delegate type, and is therefore limited to zero to four arguments.

`Relay`s must be instantiated like any other class before use.

### Properties
`uint listenerCount`
Returns the number of persistent delegates listening to this instance.