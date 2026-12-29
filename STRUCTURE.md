# Structure of the BMO system

The system is a set of repositories, one unit each, with no build or process of its own.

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
    persona["persona (optional)"]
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
  gate -. "reads, where added" .-> persona
```

A unit reaches another only through what that unit publishes: its HTTP API, events, published client or
command. Only a base library or a service's published client is imported. What differs per unit stands in
that unit: a shared mechanism gives the default, the unit gives the policy.

### The core

Nine services every BMO runs. Everything else plugs in and can be left out, stood elsewhere or replaced.

| Core service | Why it is core |
|---|---|
| `bmo-web` (console) | Decides who signs in and who may do what; every service asks it about its own key and about people. |
| `bmo-receiver` (rooms) | Where people and BMO exchange words. |
| `bmo-agency` (agents) | Runs every conversation and every job. |
| `bmo-brain` (memory) | Agents read and write memory there, and the rooms call it as a required setting. |
| `bmo-job` (to-dos) | Keeps the items and the questions. |
| `bmo-pipeline` | Carries a job through its stages; without it no job moves. |
| `bmo-gate` | The rooms call it as a required setting. |
| `bmo-secret` | The console server calls it as a required setting. |
| `bmo-pocket` (tool host) | Holds and runs the agents' tools. |

- The core is a list and a rule. Each core service keeps its own repository, process, store and port, and they
  speak through their published APIs alone.
- Core services may know one another, and a plugged service may know the core.
- The core names no plugged service and no kind of one, in code or in settings.
- Plugged services do not know one another. `bmo-project` is a plugged service.
- `bmo-cli` and `bmo-testbed` install and deploy the set; neither is counted as a core service.
- The `core` preset (`presets.toml`) installs the nine, with `bmo-cli` and `bmo-testbed`.
- `bmo-persona` is content that no preset holds; it is added by name once a supervisor is registered.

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

Each step is one unit and each hand-over a documented call; no unit decides by a provider's or an agent's
name. The receiver keeps the room and wakes an agent named by its registration, in its private chat, or in a
room that designates it alone.

## Work

```mermaid
flowchart LR
  agent["chat agent"] -- "files item" --> job["job service<br/>items · questions · leases"]
  worker["worker session<br/>(supplied by agency)"] -- "leases" --> job
  worker -- "works in" --> checkout["item's checkout"]
  job -- "job ended" --> receiver["receiver"]
  receiver -- "wakes" --> agent
```

The job service stores and serves, and never executes. A worker works in its item's checkout and in the
checkouts lent to it.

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

The company is the unit of isolation: nothing crosses from one company to another. An account stands on its
own and runs on the node it is bound to; a unit's head grants within the unit and below.

## Machines and builds

```mermaid
flowchart LR
  nodes["node service<br/>list of machines"] --> machine["node"]
  machine -- "hosts" --> engine["engine"]
  arbiter["card arbiter"] -- "places on cards" --> engine
  repo["repository"] -- "declares tests · checks · builds" --> testbed["testbed<br/>heavy queue · shared build dir"]
  testbed -- "release" --> deployment["deployment"]
```

One testbed serves every repository on a machine. Weights, datasets and run output stand where a deployment
places them, never in a repository.

## Across units

- No clock ends work: a wait waits for its event, and what runs at once is bounded by count.
- Everything inside a unit is English; what a person reads is a language pack the console holds.
- No repository holds personal data.
