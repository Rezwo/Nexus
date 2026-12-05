# Nexus

A modular data-persistence framework for Roblox experiences, written in strict Luau.

Nexus is designed to make DataStore-backed player and game data easier to manage while keeping failure handling, lifecycle management, and operational behaviour explicit.

## What it includes

- **Session-based stores** for loading, reading, updating, saving, and releasing keyed data.
- **Session coordination and locking** to reduce conflicting writes.
- **Schema validation and migrations** for evolving saved data structures.
- **Retry and circuit-breaker utilities** for handling transient service failures.
- **Cross-key transactions** with snapshots and rollback reporting. These are best-effort application-level transactions, not atomic database transactions.
- **Operational controls** including write semaphores, request budgeting, memory budgeting, telemetry, and debug hooks.
- **Additional modules** for player stores, leaderboards, inboxes, version history, audit logs, soft deletes, and middleware.
- **Mock DataStore utilities** and test suites for exercising failure and boundary cases.

## Design

The public entry point is `init.luau`. It exposes the store factory and shared utilities while implementation details are split into modules such as `Store`, `Session`, `Lock`, `Retry`, `Validation`, `Transaction`, and `Telemetry`.

The implementation uses strict Luau types and a result-based error model. Store operations return structured success/error results rather than relying exclusively on thrown errors.

## Example

The repository's test harness demonstrates the intended configuration shape:

```lua
local Nexus = require(path.to.Nexus)

local Store = Nexus.CreateStore({
    Name = "PlayerData",
    Schema = {
        Version = 1,
        Default = {
            Coins = 0,
            Inventory = {},
        },
    },
})

local result = Store:Load("player-key")
if result.Passed then
    Store:Update("player-key", function(data)
        data.Coins += 10
        return data
    end)

    Store:Save("player-key")
    Store:Close("player-key")
end
```

Adapt the module path and schema to your experience. Review the result from every operation and handle failures according to your game's requirements.

## Testing

The repository includes server-side test scripts and a mock DataStore implementation. The tests cover areas including:

- schema validation and migration;
- serialization and size boundaries;
- save/load behaviour;
- failure injection and error handling;
- session lifecycle and shutdown behaviour;
- transaction and concurrency-related cases.

Run the test scripts in a Roblox Studio test place with the repository's modules installed in the expected hierarchy.

## Status and limitations

Nexus is an actively developed project. Its tests and mocks help validate expected behaviour, but they do not reproduce every production DataStore condition. In particular, Roblox service throttling, outages, server shutdown timing, and multi-server contention should be tested in a controlled live environment before relying on the framework for critical player data.

Cross-store rollback cannot provide true atomicity: a failure after one participant has committed can leave a partially committed outcome, which Nexus reports explicitly.

## Technology

- Luau
- Roblox DataStoreService
- Roblox server runtime
- Strict typing and modular architecture

## Repository

[Source code](https://github.com/Rezwo/Nexus)
