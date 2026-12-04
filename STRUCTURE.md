# Structure of the BMO system

## Units

```mermaid
flowchart TB
  subgraph base["base/ — libraries any unit may import"]
    chat["bmo-chat"]
    text["bmo-text"]
    ui["bmo-ui"]
    transport["bmo-app-transport"]
  end
  subgraph resources["resources/ — content, runs nothing"]
    persona["persona"]
    skills["skills"]
  end
  subgraph services["services/ — one service each"]
    providers["providers"]
    receiver["receiver + tool host"]
    gate["gate"]
    brain["memory service"]
    agency["agency"]
    job["job service"]
    console["console"]
    node["node service"]
    arbiter["card arbiter"]
    testbed["testbed"]
  end
  subgraph tools["tools/ — one folder per tool"]
    tool["tool manifests"]
  end
  services -- "import" --> base
  services -. "HTTP API · events · client · command" .-> services
  receiver -- "serves" --> tool
  agency -- "reads" --> skills
  gate -- "reads" --> persona
```

## A turn

```mermaid
sequenceDiagram
  participant Room
  participant Provider
  participant Receiver
  participant Gate
  participant Memory as Memory service
  participant Agency
  participant Tools as Tool host
  Room->>Provider: words
  Provider->>Receiver: message
  Receiver->>Receiver: whom the words wake
  Receiver->>Gate: turn
  Gate->>Memory: reference
  Gate->>Agency: sanitised turn
  Agency->>Tools: tool calls of the session
  Agency-->>Gate: answer
  Gate-->>Receiver: answer
  Receiver-->>Provider: reply
  Provider-->>Room: reply
```

## Work

```mermaid
flowchart LR
  agent["chat agent"] -- "files item" --> job["job service<br/>items · questions · leases"]
  worker["worker session<br/>(supplied by agency)"] -- "leases" --> job
  worker -- "works in" --> checkout["item's checkout"]
  job -- "job ended" --> receiver["receiver"]
  receiver -- "wakes" --> agent
```

## Accounts

```mermaid
erDiagram
  COMPANY ||--o{ UNIT : "holds"
  UNIT ||--o{ UNIT : "holds"
  UNIT ||--o{ ACCOUNT : "holds"
  ACCOUNT ||--o{ IDENTITY : "one per platform"
  ACCOUNT ||--o{ AGENT : "owns"
  ACCOUNT }o--|| NODE : "runs on"
  AGENT ||--|| SESSION : "one across rooms"
```

## Machines and builds

```mermaid
flowchart LR
  nodes["node service<br/>list of machines"] --> machine["node"]
  machine -- "hosts" --> engine["engine"]
  arbiter["card arbiter"] -- "places on cards" --> engine
  repo["repository"] -- "declares tests · checks · builds" --> testbed["testbed<br/>heavy queue · shared build dir"]
  testbed -- "release" --> deployment["deployment"]
```
