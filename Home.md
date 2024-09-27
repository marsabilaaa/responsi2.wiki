![[firstDiagram.png]]
<details>
```
@startuml firstDiagram
participant user as F
participant Fly as F1
participant LinkAja as F2
autonumber
F -> F1 : request unbinding
F1 -> F2 : request unbinding
F2 -> F2 : unbind account
F2 --> F1 : return unbinding success
F1 --> F : return unbinding success
@enduml
```
</details>