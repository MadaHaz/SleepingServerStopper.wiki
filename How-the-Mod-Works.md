# How the Mod Works

The mod is built in three layers. The loader-specific code is kept as thin as possible, so the logic is written and tested once.

```mermaid
flowchart LR
    A["Loader entrypoint<br/>(Fabric / Forge / NeoForge event)"] --> B["SleepingServerStopper<br/>(src/, Minecraft glue)"]
    B --> C["ShutdownController<br/>(core/, all the logic)"]
    C -- "ServerHandle" --> B
    C -- "Scheduler" --> D["Daemon timer thread"]
```

## 1. Loader entrypoints
Each loader has a small class that subscribes to four events and forwards them:

| Event | Fabric | Forge / NeoForge |
| :-- | :-- | :-- |
| Server started | `ServerLifecycleEvents.SERVER_STARTED` | `ServerStartedEvent` |
| Server stopping | `ServerLifecycleEvents.SERVER_STOPPING` | `ServerStoppingEvent` |
| Player joined | `ServerPlayConnectionEvents.JOIN` | `PlayerEvent.PlayerLoggedInEvent` |
| Player left | `ServerPlayConnectionEvents.DISCONNECT` | `PlayerEvent.PlayerLoggedOutEvent` |

They're in `src/main/java/net/madahaz/sleepingserverstopper/<loader>/`, and in each `legacy/<loader>-<mc>/src/`. Older versions use the event names of their time (for example `FMLServerStartedEvent` before 1.18).

## 2. `SleepingServerStopper` (glue)
[`src/.../SleepingServerStopper.java`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/src/main/java/net/madahaz/sleepingserverstopper/SleepingServerStopper.java) connects Minecraft to `core/`:

- On server start, it returns straight away unless `isDedicatedServer()` is true. That's why the mod is inactive in singleplayer and on LAN.
- It loads the config, creates a `ShutdownController`, and gives it a `ServerHandle`: `playerCount()` → `getPlayerCount()`, `stop()` → `halt(false)`, `execute(task)` → `MinecraftServer.execute` (runs the task on the server thread).
- On player leave, it counts the players left **without** the one leaving. Loaders differ on whether that player has already been removed from the list, so counting it out explicitly gives the right answer on every loader.

## 3. `ShutdownController` (logic)
[`core/.../ShutdownController.java`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/core/src/main/java/net/madahaz/sleepingserverstopper/core/ShutdownController.java):

```mermaid
stateDiagram-v2
    [*] --> Idle: server started (shutdownOnLaunch=false, or players online)
    [*] --> CountingDown: server started, empty, shutdownOnLaunch=true
    Idle --> CountingDown: last player left
    CountingDown --> Idle: player joined (countdown cancelled)
    CountingDown --> Stopping: timer fired, still 0 players
    CountingDown --> Idle: timer fired, players online (abort)
    Stopping --> [*]: halt(false)
```

Details worth knowing:
- **Real-time timer, not ticks.** `Scheduler.daemon()` uses a single-thread `ScheduledExecutorService`. From 1.21.2 vanilla pauses ticking when the server is empty, which is exactly when the countdown needs to run.
- **Daemon thread.** The timer thread is a daemon, and `onServerStopping` shuts it down, so it never keeps the JVM alive after the server stops.
- **Back on the server thread.** When the timer fires, the work is passed to `ServerHandle.execute`, so the player count check and `halt` run on the server thread.
- **Generation counter.** Each start or cancel increments `generation`. A timer that fires after it has been cancelled sees an old number and does nothing, which avoids a race between "player joined" and "timer fired".
- **Final check.** Before stopping, the controller checks the player count again. If anyone is online it logs `Abort shutdown` instead.
- All public methods are `synchronized`.

## Config: `SSSConfig`
[`core/.../SSSConfig.java`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/core/src/main/java/net/madahaz/sleepingserverstopper/core/SSSConfig.java) reads `config/sleepingserverstoppermod.properties` with `java.util.Properties`. It enforces the 1 minute minimum, falls back to defaults on bad values, and writes the file back so it always lists both keys. Using a plain `.properties` file, rather than each loader's config system, means one config format works on every loader and version. See [[Configuration]] for the user-facing side.

## Tests
- `core/src/test/.../ShutdownControllerTest.java` drives the controller with a fake scheduler and server.
- The smoke test (`test/smoke/run.mjs`) boots real servers and has a bot join and leave. See [[Building, Testing and Releasing|Building-Testing-and-Releasing]].
