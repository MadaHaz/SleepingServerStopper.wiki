# Building, Testing and Releasing

The full guides are in the repo, so they stay in step with the code. This page is a quick start.

## Build
```sh
./gradlew :core:test                    # unit tests
./gradlew buildAll                      # every modern jar -> build/libs/<mod version>/
./gradlew -p legacy/forge-1.12.2 build  # one legacy jar -> legacy/forge-1.12.2/build/libs/
```
On Windows use `.\gradlew.bat`. Gradle downloads the JDKs it needs. A cold build of everything takes 10 – 20 minutes.

More detail: [README → Building](https://github.com/MadaHaz/SleepingServerStopper#building).

## Test
The smoke test boots a real dedicated server for every Minecraft version each jar claims, has a bot join and leave, and checks the `[SSS]` log lines. It needs Node.js 22+ and Docker.

```sh
cd test/smoke && npm ci && cd ../..
node test/smoke/run.mjs --build --no-manual
```

Full guide: [`docs/TESTING.md`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/docs/TESTING.md).

## Release
Releases are uploaded to Modrinth and CurseForge by hand. The checklist, and the game versions to tick for each jar: [`docs/RELEASING.md`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/docs/RELEASING.md).

## CI
GitHub Actions builds every jar and runs the unit tests on pushes to `dev` and `master` and on pull requests. The smoke test only runs on Actions when started by hand.

## Using an AI coding agent?
[`AGENTS.md`](https://github.com/MadaHaz/SleepingServerStopper/blob/master/AGENTS.md) has step-by-step instructions for running the tests and diagnosing failures.
