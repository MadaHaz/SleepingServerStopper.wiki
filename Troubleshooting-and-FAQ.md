# Troubleshooting and FAQ

## What the log lines mean
Every line the mod writes contains `[SSS]`. To see only these, search the console or `logs/latest.log` for that text.

| Log line | Meaning |
| :-- | :-- |
| `[SSS] Shutdown time: N minute(s), shutdown on launch: true` | The mod loaded and read its config. |
| `[SSS] Server empty - Server will shutdown in N minute(s)!` | The server is empty, and the countdown has started. |
| `[SSS] Player joined - Server shutdown cancelled.` | Someone joined during the countdown, so it was stopped. |
| `[SSS] Server empty - Server shutting down.` | The countdown finished with nobody online, so the server is stopping. |
| `[SSS] Abort shutdown - N connected player(s).` | The countdown finished, but players were online. The server stays up. |

## The mod isn't doing anything
**There is no `[SSS] Shutdown time` line.** The mod didn't load.
- Check that the jar matches both your **loader** and your **Minecraft version** in the [*Choose your file* table](https://github.com/MadaHaz/SleepingServerStopper#choose-your-file). A Fabric jar won't load on Forge, and each jar declares the range of versions it supports.
- On Fabric, check that Fabric API is installed.
- Look near the top of the log for the loader's list of mods, or for an error naming `sleepingserverstoppermod`.

**There is a `Shutdown time` line, but the countdown never starts.**
- With `shutdownOnLaunch=false`, the countdown only starts after a player has joined and left. See [[Configuration]].
- The countdown starts only when the player count reaches 0. Check that nobody is still connected, bots and AFK players included.

**It's a singleplayer world or a world opened to LAN.** The mod does nothing there, on purpose.

## The server stopped, but did not start again
Restarting is SleepingServerStarter's job, not this mod's. Check its configuration. See [[Setup with SleepingServerStarter|Setup-with-SleepingServerStarter]].

## Can I make the countdown shorter than 1 minute?
No. 1 minute is the minimum. Lower values are raised to 1.

## Does the countdown depend on server ticks?
No. It uses real time. From Minecraft 1.21.2, an empty server pauses ticking, so a tick-based timer would never finish.

## Reporting a problem
[Open an issue](https://github.com/MadaHaz/SleepingServerStopper/issues). Include:
- your Minecraft version, your loader and its version, and the jar name
- the `[SSS]` lines from `logs/latest.log`, or the whole log if the server crashes
