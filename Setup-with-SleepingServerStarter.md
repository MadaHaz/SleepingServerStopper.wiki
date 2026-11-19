# Setup with SleepingServerStarter

The two programs split the work:

| | Does |
| :-- | :-- |
| [SleepingServerStarter](https://github.com/vincss/mcsleepingserverstarter) | Listens on the server's port while the server is off, and starts it when a player tries to connect. |
| **Sleeping Server Stopper** (this mod) | Runs inside the Minecraft server, and stops it once nobody has been online for the configured time. |

Together they keep the server off while nobody is playing, which saves memory and CPU on a shared machine or a rented host.

## Installing the mod
1. Pick the jar for your loader and Minecraft version from the [*Choose your file* table](https://github.com/MadaHaz/SleepingServerStopper#choose-your-file).
   - **Fabric** also needs [Fabric API](https://modrinth.com/mod/fabric-api).
   - **NeoForge 1.20.1** is a fork of Forge, so use the Forge jar there.
2. Put the jar in the server's `mods/` folder.
3. Start the server once. The mod writes `config/sleepingserverstoppermod.properties`. See [[Configuration]].

Only the server needs the mod: players join with an ordinary client, and do not need to install it. In singleplayer and on LAN worlds the mod does nothing, so it is safe to leave it in a modpack.

## Setting up SleepingServerStarter
Follow the [SleepingServerStarter README](https://github.com/vincss/mcsleepingserverstarter#readme). In its settings, set the command it runs to start your modded server (for example your `run.sh` / `run.bat`, or the `java -jar ...` line you normally use).

When the mod stops the server, the server process exits normally, and the starter goes back to waiting for players.

## Checking it works
Start the server and watch the console. You should see:

```
[SSS] Shutdown time: 2 minute(s), shutdown on launch: true
[SSS] Server empty - Server will shutdown in 2 minute(s)!
```

Join, and you should see `[SSS] Player joined - Server shutdown cancelled.` Leave, and the countdown starts again. See [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]] if you don't see these lines.
