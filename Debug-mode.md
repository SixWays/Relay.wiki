Debug mode helps diagnose ["dangling" or "lapsed" listeners](https://en.wikipedia.org/wiki/Lapsed_listener_problem), a common garbage collection issue in event-driven architecture. It tracks all AddListener calls and outputs a log of all existing relays and their listeners on demand.

### Example Output
```2 current relay listeners for Main Camera (MyClass):
 (1) Void MyMethod(Int32)
   AddListener traces: (including for listeners which have since been removed!)
     [0]:
       MyClass::Start() (at C:\Users\Sigtrap\Documents\Unity\RelayProjectGit\Assets\MyClass.cs:10)
 (1) Void MyMethod2()
   AddListener traces: (including for listeners which have since been removed!)
     [0]:
       MyClass::Start() (at C:\Users\Sigtrap\Documents\Unity\RelayProjectGit\Assets\MyClass.cs:11)```