# Adding a Minecraft Version

Most new Minecraft releases don't need new code: the existing jar for that loader often keeps working. Try the cheap option first.

## 1. Try widening an existing range
1. In [`stonecutter.properties.toml`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/stonecutter.properties.toml), find the node whose range ends just before the new version.
   - For a `legacy/` build, the range is the Minecraft `versionRange` in its `META-INF/mods.toml` (on 1.12.2 and 1.7.10, `acceptedMinecraftVersions` in the `@Mod` annotation), and the test versions are in its `smoke.properties`.
2. Widen `mod.mc_compat` and `mod.mc_label` to include the new version.
3. Add the new version to `mod.smoke_versions`.
4. Rebuild and smoke test that target:
   ```sh
   node test/smoke/run.mjs --build --no-manual --only <mc>-<loader>
   ```
   (`node test/smoke/run.mjs --list` shows target ids.)

If it passes, you're done with the code: go to step 3 below.

## 2. If the jar breaks: add a node
A real incompatibility shows up as a crash naming the mod, or as the mod not reacting to joins and leaves (see the failure table in [`AGENTS.md`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/AGENTS.md#diagnosing-a-failure)). Then:

- **Modern builds:** add a new `[loader."<mc>"]` table to `stonecutter.properties.toml`, built against the lowest version of the new range, and register it in `settings.gradle.kts`. Put version-specific code behind `//? if` comments in `src/`.
- **Tooling the modern build can't handle** (a new event bus, a big loader change): add a standalone build under `legacy/<loader>-<mc>/`, copying the closest existing one.

Narrow the old node's range so the two don't overlap.

## 3. Update the five places
If you change a range, it has to match in all of these places (from [`docs/RELEASING.md`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/docs/RELEASING.md)):

1. The jar metadata: `mod.mc_compat`, or the legacy build's `mods.toml` / `@Mod` annotation
2. The smoke test list: `mod.smoke_versions`, or `smoke.properties`
3. The jar table in `docs/RELEASING.md`
4. The compatibility tables in `README.md`
5. The timeline in `docs/version-coverage.svg`

The wiki doesn't list versions, so it doesn't need updating.
