# AHA Script Sync setup

This repository uses Roblox Studio's built-in Script Sync. Rojo is not used.

## Required folder mappings

Select each listed Explorer folder in Studio and use **Script Sync â†’ Sync with Directoryâ€¦**. Sync only these script folders; keep models and other assets outside them.

| Place | Explorer folder | Local directory |
|---|---|---|
| Lobby (`111517900649279`, root place) | `ReplicatedStorage/Shared` | `src/lobby/shared/Shared` |
| Lobby (`111517900649279`, root place) | `ServerScriptService/Server` | `src/lobby/server/Server` |
| Lobby (`111517900649279`, root place) | `StarterPlayer/StarterPlayerScripts/Client` | `src/lobby/client/Client` |
| Museum (`105422927526416`) | `ReplicatedStorage/Shared` | `src/museum/shared/Shared` |
| Museum (`105422927526416`) | `ServerScriptService/Server` | `src/museum/server/Server` |
| Museum (`105422927526416`) | `StarterPlayer/StarterPlayerScripts/Client` | `src/museum/client/Client` |

The paths shown are the actual synced folder locations on disk. The two places should keep any future shared modules in sync by copying reviewed changes between their `shared` directories; mapping both places to the same live directory is not configured.

## Verification status

- Local mapping directories exist.
- Lobby Explorer folders were created and verified in Studio.
- Museum (`105422927526416`) belongs to the same experience (`10785658057`) as the Lobby. Its three required Explorer folders were verified in Studio and the place was saved without publishing.
- On 2026-12-12, temporary local module, server, and client scripts synchronized into the corresponding Explorer folders in both places. Studio Play tests passed: each server and client required its place-specific shared module and logged success. The temporary files were removed and their removal from all six Explorer folders was verified.
- On 2026-12-12, a temporary ModuleScript created and edited in each place's `ReplicatedStorage/Shared` appeared with the expected initial and edited contents in its corresponding local directory. Deleting each script in Studio removed its local file.
- Studio-to-local verification covered the Shared mapping in each place; published servers were not tested.

