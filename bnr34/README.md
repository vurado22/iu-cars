# Nissan Skyline GT-R BNR34

Car mod for **Initial Unity / Initial Unity: Reborn**. Base model by **RKGaming**
(made for Assetto Corsa); conversion, rework and setup by **Vurado22**.

![rear at night](screenshots/01-rear-night.jpg)
![rear three-quarter](screenshots/02-rear-quarter-night.jpg)
![headlights](screenshots/03-front-headlights.jpg)
![side](screenshots/04-side-daylight.jpg)

## Conditions of use

You may download, drive, modify and re-share this car, provided that:

1. **The credit line `Edit by Vurado22` appears under the model name** wherever the
   car is shown — on the in-game or garage caption, on a mod page, in an archive
   listing, in a video description or on a thumbnail card. The line stays legible
   and is not cropped out.
2. The base model stays credited to **RKGaming**. Neither credit is removed by a
   re-upload, a re-pack or a "compilation".
3. If you edit it further, keep `Edit by Vurado22` and add your own line below it,
   e.g. `Edit by SomebodyElse`.
4. It is never sold, never placed behind a paywall or download gate, and never
   included in a paid pack.

Asking first before reposting is not required, but it is welcome.

## Credits and rights

- Car model, textures and interior: **RKGaming**, originally built for Assetto Corsa.
- Unity conversion, materials, lighting, physics setup, effects, licence plate: **Vurado22**.
- Game and its car framework: the Initial Unity developers. This mod is not
  affiliated with or endorsed by them.

> **Open point.** The Assetto Corsa original carries its own license terms, and
> those govern the base mesh and textures — not this repository. Before you
> redistribute this conversion outside the Initial Unity community, check RKGaming's
> stated conditions for the original car.

## The file

`bnr34` — 14 530 272 bytes, SHA-256
`EBB4507FCA6AFFD1E1C48F197697731A2E5E66CAF6965FDD14AEC0601660EE3D`

It is in the game's own encrypted car-container format, the same form the game ships
its cars in. The game decrypts it at load time, so it works for players as-is and
needs no key, no tool and no extra step from anyone installing it. Its internals are
readable only with the key, which is the point: the rework stays intact.

## Installation

<!-- TO FILL: the exact folder the game loads player cars from, and whether the
     file keeps this name or needs an extension. Do not guess this in a README -
     verify once in a working install and write down what actually happened. -->

## What is inside (measured, not claimed)

- 159 component objects across 38 distinct types — the game's full car framework:
  `CarController`, `PowerTrain`, `Downforce`, `AntiRollBar`, `WheelCollider`,
  `WheelFrictionModifier`, `BrakesGlow`, `RimBlur`, `SmokeEmitter`, `TyreTrail`,
  `WaterTrail`, `WetChecker`, `WetDecal`, `AuraLight`, `CarAudio`, `Telemetry`,
  `NetworkSync`, colliders and lights.
- Node table: `CAB` 3 661 816 B, `.resS` 48 684 772 B, `.resource` 401 984 B — which
  sums exactly to the 52 748 572 B decompressed payload, so the container is
  internally consistent.
- Header: UnityFS format 7, engine 2021.1.10f1.
- The block hash field is all zeros — this container carries no integrity checksum,
  so there is nothing in it that patches or sidesteps a validation check.
- Mesh and material names still show the original AC content: `Nismo_R-tune_front_bumper_grill`,
  `Brembo_LF_*`, `recaro_SP-A_*`, `adv_superadvanrv2_wheel_*`, `nismo_steering_wheel_stitching`.

**What I changed specifically:** <!-- TO FILL: your own changelog. Only you know
     which of the above is yours. Suggested lines: body kit, interior swap, rims,
     livery, headlight and taillight emissives, tyre and suspension values, mass,
     drivetrain, audio, damage or dirt behaviour. -->

## Verified / not verified

Verified here: the file is byte-identical to the source, decrypts to a valid UnityFS
bundle, parses cleanly, and its node table matches its payload size.

**Not verified: that the game loads it.** Nothing was launched. The only real test is
dropping it into a working install and driving it.
