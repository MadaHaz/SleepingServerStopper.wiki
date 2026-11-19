# Sleeping Server Stopper

A server-side mod for Fabric, Forge and NeoForge that shuts a dedicated server down once it has been empty for a set number of minutes. It is a port of the [Empty Server Stopper Spigot plugin](https://github.com/vincss/mcEmptyServerStopper), meant to be paired with [SleepingServerStarter](https://github.com/vincss/mcsleepingserverstarter), which starts the server again when someone tries to join.

**Which file do I download?** Use the [*Choose your file* table in the README](https://github.com/MadaHaz/SleepingServerStopper#choose-your-file). Each jar covers a range of Minecraft versions, and the table is kept up to date with every release. Downloads are on [Modrinth](https://modrinth.com/project/nuRsj5Nz).

## Running a server
- [[Setup with SleepingServerStarter|Setup-with-SleepingServerStarter]]: install the mod and pair it with the starter
- [[Configuration]]: the two settings and how they behave
- [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]]: what the `[SSS]` log lines mean, and common problems

## Contributing
- [[Codebase Structure|Codebase-Structure]]: how one codebase builds a jar for every loader and version range
- [[How the Mod Works|How-the-Mod-Works]]: the countdown logic and how each loader feeds it events
- [[Adding a Minecraft Version|Adding-a-Minecraft-Version]]: widening a range or adding a new build
- [[Building, Testing and Releasing|Building-Testing-and-Releasing]]: commands, plus links to the full guides in the repo

Found a bug or want another version supported? [Open an issue](https://github.com/MadaHaz/SleepingServerStopper/issues).
