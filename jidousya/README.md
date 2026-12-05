# 児童車 — jidōsha

Car mod for **Initial Unity / Initial Unity: Reborn**.

**Original 3D model by Vurado22** — mesh, UVs, textures and setup, built from
scratch. Not a port, not a conversion of somebody else's car. The name is Japanese:
児童車 reads *jidōsha* and means a children's vehicle, the small ride-on kind.

![front](screenshots/01.jpg)
![in game](screenshots/02.jpg)
![in game](screenshots/03.jpg)
![in game](screenshots/04.jpg)

## Conditions of use

You may download, drive, modify and re-share this car, provided that:

1. **The credit line `Model by Vurado22` appears under the model name** wherever the
   car is shown — the in-game or garage caption, a mod page, an archive listing, a
   video description or a thumbnail card. It stays legible and is not cropped out.
2. If you edit it further, keep `Model by Vurado22` and add your own line below it,
   e.g. `Edit by SomebodyElse`.
3. It is never sold, never placed behind a paywall or download gate, and never
   folded into a paid pack.

Re-posting is allowed as long as those lines survive. A heads-up message is welcome
but not required.

<!-- TO FILL, optional: if this was modelled after one specific real vehicle or after
     someone's particular design, name it here. The translation of the word is above;
     the specific subject is yours to state. -->

## The file

`jidousya` — 8 421 728 bytes, SHA-256
`16d5b268a68d827e9350b40499be7329e7b2e5d3caf8d94af94d54503e71c47e`

Shipped in the game's own encrypted car-container format, the same form the game uses
for its cars. The game decrypts it at load time, so players need no key and no tooling.

## What is inside (measured)

- Header: UnityFS format 7, engine 2021.1.10f1, flags `0x43`.
- Node table: `CAB` 1 407 920 B, `.resS` 20 560 276 B, `.resource` 4 237 760 B — sums
  exactly to the 26 205 956 B decompressed payload, so the container is self-consistent.
- Block hash field is all zeros: no integrity checksum in this container, and nothing
  in it that patches or sidesteps a validation check.
- 64 component objects across 32 types, one of each unique system:
  `CarController`, `PowerTrain`, `DriftAssist`, `Downforce`, `AntiRollBar`,
  `CarAudio`, `Telemetry`, `NetworkSync`, `CarLighting`, `CarReset`, `CollisionHandler`,
  4× `WheelCollider` with `WheelFrictionModifier`, `RimBlur`, `BrakesGlow`,
  `DirtEmitter`, `WheelWetEffects`, plus colliders.
- 105 named meshes, materials and textures, including `rim`, `bolts`, `rotor_rf_SUB0`,
  `Glass`, `rim_round`, `H_EX_CHROME`.

**Worth a look before you claim every byte:** a few referenced entries carry names that
read like reused library content rather than parts of this model — `4c_int1_4977_P` and
similar audio clips, `Splash01Normal`, `speed_digits_*`, `Dirt_cloud`. Those are the
usual shared effect and UI assets, but if any of them came out of another car's pack,
say so in the credits. The mesh being yours does not automatically make every sound
file yours.

## Verified / not verified

Verified: byte-identical to the source file, decrypts to a valid UnityFS bundle,
parses cleanly, node sizes match the payload, four screenshots are complete JPEGs.

**Not verified: that the game loads it.** Nothing was launched here. The real test is
installing it and driving it.

## Installation

<!-- TO FILL: the folder the game loads player cars from and whether the file keeps
     this name. Verified once in a working install beats a guess. -->
