# Structure of the BMO system

Only the owner changes this document. It states the system's macro structure: what each part is for and
how it works.

## Units

- The system is a set of repositories, one unit each; the whole has no build and no process of its own.
- Four folders hold the units: `base/` (libraries another unit may import), `resources/` (content such as
  persona and skills, which runs nothing), `services/` (one service each, the platform's mechanism among
  them) and `tools/` (one folder per tool).
- A unit reaches another only through what that unit publishes — its HTTP API, events, published client or
  command — and imports nothing of another but a base library or a service's published client.
- What differs per unit stands in that unit: a shared mechanism supplies the default and the unit supplies
  the policy; no central table names the units.

## The platform's mechanism

- One testbed serves every repository on a machine: a queue for heavy builds and tests, a shared build
  directory, quick checks and release-based deployments.
- One entry command, `bmo`, finds each unit's own command and hands over to it.

## How a turn goes

1. A room's words reach the provider that serves its platform.
2. The receiver keeps the room and decides whom the words wake.
3. The gate sanitises the turn and picks its reference from the memory service and the persona layers.
4. Agency carries the turn in a session of the agent's role and model, with the tools the tool host serves.
5. The answer passes the gate, returns to the receiver and goes into the room through the provider.

## How work goes

- The job service stores items, their questions, queues and leases, and executes nothing.
- A chat agent files a request as an item; a worker leases it and works in its checkout; the receiver wakes
  the agent that filed it when the job ends.
- Workers are sessions agency supplies, placed where the pool allows.

## Tools

- A tool declares itself by a manifest; the tool host serves it under the namespaces, capabilities and grants
  of the calling session.

## Accounts, companies and units

- An account stands on its own: its roles, agents and their settings, sessions and pool count are its own, and
  its sessions run on the node it is bound to.
- A user is one person across providers: each platform identity links to their one account.
- The company is the unit of isolation: works, rooms, memories, people and search belong to one company, and
  the owner reaches every company.
- The owner places companies, units and people; a unit's head grants within their unit and below.
- An agent has one session and one persona across its account's rooms and providers.

## When an agent wakes

- A message wakes a designated agent when it names the agent by a registered name, in a private chat with it,
  or in a room that designates it alone; a room it woke keeps a window in which the talk goes on unnamed.
- A tool, or the end of a job the agent filed, wakes it with a quiet instruction.

## Machines

- The node service is the one list of machines; an engine stands on a node, and the card arbiter places
  engines on the cards.
- Weights, datasets and run output stand where a deployment places them, never in a repository.

## Rules every unit holds

- No clock ends work: a wait waits for its event, and what runs at once is bounded by count.
- Inside a unit everything is English; what a person reads is a language pack the console holds.
- No personal data in any repository.
