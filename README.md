# ASE-DeathCacheRetriever

A player recovers their OWN death bag or corpse: the items are moved into their inventory rather than the player teleported to the body. Ownership is read from the survivor ID ARK stamps on the cache, so no other player's body can ever be reached.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Commands**
- `deathcacheretriever.reload` (console, admin)

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/DeathCacheRetriever/` and run `plugins.load DeathCacheRetriever` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
