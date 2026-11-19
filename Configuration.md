# Configuration

On first launch the mod writes `config/sleepingserverstoppermod.properties`:

```properties
# Sleeping Server Stopper
# How many minutes the server must be empty before it shuts down. (Minimum is 1 minute!)
shutdownTimeInMinutes=2
# Should the shutdown countdown start as soon as the server launches?
shutdownOnLaunch=true
```

Edit it while the server is stopped. Changes are read on the next start.

## `shutdownTimeInMinutes`
How long the server must stay empty before it stops. Default **2**.

- The minimum is **1**. Lower values (0 or negative) are raised to 1.
- If the value is not a whole number, the mod logs a warning and uses 2.

## `shutdownOnLaunch`
Default **true**.

- `true`: if nobody is online when the server finishes starting, the countdown starts straight away. This is what you want with SleepingServerStarter: if the player who woke the server never actually joins, it still goes back to sleep.
- `false`: the countdown only starts after a player has joined and the server has become empty again. A freshly started server stays up until someone has played on it.

## Good to know
- The file is rewritten on every start, so it always contains both keys. Missing or invalid values are replaced with the defaults, and comments you added are lost.
- When the countdown finishes, the mod checks the player count once more. If someone is online, it doesn't stop the server.

## Upgrading from 3.x
Versions before 4.0 used `sleepingserverstoppermod-common.toml` or a `.cfg` file. Those files are no longer read. Copy your values into the new `.properties` file, then delete the old one.
