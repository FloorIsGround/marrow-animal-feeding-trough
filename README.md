# Animal Feeding Trough for Marrow

An unofficial port of [Slexom’s Animal Feeding Trough](https://www.curseforge.com/minecraft/mc-mods/animal-feeding-trough) for Minecraft Java 26.4.1. Put wheat in a trough in a cow pen and leave an open route to it. Eligible adults walk over, eat one wheat each and enter love mode. Minecraft handles pairing, babies and cooldowns.

Version **0.1.2** targets [Fabric 1.1.0+1.20.1](https://www.curseforge.com/minecraft/mc-mods/animal-feeding-trough/files/5305053). It runs on **Marrow 0.3.26** on both the server and the client. No additional mod, scheduler or configuration is required.

<!-- release-gallery -->
![Two adult cows enter love mode after eating wheat at the trough.](docs/media/hearts.png)

[Download 0.1.2](https://github.com/FloorIsGround/marrow-animal-feeding-trough/releases/tag/v0.1.2) · Install on both client and server · [Release checks](release/README.md)

<details>
<summary>More gameplay screenshots</summary>

![Two cows approach a trough stocked with sixteen wheat.](docs/media/approach.png)

Two cows approach a trough stocked with sixteen wheat.

![A calf joins the two adults in the pen after feeding.](docs/media/family.png)

A calf joins the two adults in the pen after feeding.

</details>

<!-- /release-gallery -->

## Reload fix in 0.1.1

When a chunk returns, its sections can arrive on different ticks. The trough now keeps its saved food and experience until the block can be checked. Upgrade before loading important saves. This fix cannot restore a row already lost in 0.1.0.

## Using the trough

Craft one trough with five wooden slabs in a crafting table. Place a slab at each end of a row, then fill the row immediately below it.

```text
[slab]        [slab]
[slab] [slab] [slab]
```

- Use the block to open its single slot. Click or shift-click to move stacks. Hoppers can insert and extract items.
- The slot accepts non-food items too. Animals only eat a stack that passes the current game's breeding-food check. Try wheat for cows and sheep, carrots for pigs, or wheat seeds for chickens.
- A single adult can eat. Leave food for two compatible adults if you want a baby. Keep both the trough and the animals in loaded chunks.
- When nobody is close to the trough, it can collect nearby experience orbs. Sneak and use it with an empty main hand to take the stored experience.
- Break the block to recover the contents. This version also returns stored experience as orbs.

The hay surface shows the **item count**, even for items that normally stack to fewer than 64. A comparator reads the fraction of the slot filled. One iron pickaxe gives signal 15 with the hay at level 1.

| Count | 0 | 1–15 | 16–31 | 32–47 | 48 or more |
| --- | --- | --- | --- | --- | --- |
| Level | Empty | 1 | 2 | 3 | 4 |

The Marrow mod ID is `animal-feeding-trough`. The item and block both use `animal_feeding_trough:feeding_trough`. Look near the composter in Functional Blocks or use `/give @s animal_feeding_trough:feeding_trough` in a test world with cheats enabled.

## Build

Use the matching Marrow 0.3.26 CLI, SDK and native library with Blood 0.0.26. From the repository root, choose an output directory **outside** the mod tree.

```sh
out=$(mktemp -d)
marrow check . --strict-wiring --sandbox --blood --check-textures --check-animations
marrow test .
marrow pack . --no-shrink -o "$out/packages"
marrow fuse . --mc 26.4.1 --compile --sandbox --check-sides -o "$out/trough.clot"
```

The pack command writes a source archive and a companion asset ZIP. The flag `--no-shrink` preserves the JSON files byte for byte. Fuse from the source directory. Use the same source and mod versions for every side. Compile for the target platform. The source also works as a sibling of other mods in a Marrow pack. The save format belongs to this implementation. It does not import Fabric worlds or inventories.

## Optional simulated tick service

The built-in schedule works independently. Empty troughs have no feeding deadline. A stocked trough first scans after 1–5 running ticks, then normally every 10. A world can start up to 32 scans per tick. A delayed trough gets one scan when served. Freezing pauses the clock, stepping advances it, and unloading removes the deadline. No animal is fed for missed time.

### Single-package setup ([Pulse](https://github.com/FloorIsGround/marrow-pulse))

Install the optional server-only **[Pulse](https://github.com/FloorIsGround/marrow-pulse)** package (`pulse` `0.1.0+`) alongside Animal Feeding Trough in your server or single-player pack and rebuild. The mod detects `pulse.sim.v1` automatically on the first running tick (with backwards-compatible fallback to `blood_marrow.sim_sched_host.v1`). No client add-on, separate scheduler library, kit or governor is needed. Use only one copy of the host. To switch back, leave Pulse out of the next build.

The service schedules work in loaded chunks. It never loads chunks or grants extra work for time away. The cost of service calls depends on the workload.

### Alternative setup for developers with split sources

For a local integration with the optional scheduler, place the two separately supplied packages `marrow_sim_host` and `marrow_sim_sched` beside this mod **before fusing**. The tested version pairs are host 0.1.0 with scheduler 0.2.0 and host 0.2.0 with scheduler 0.3.0. Provider distribution is pending. No TPS governor is needed. Given a directory `$provider` containing those two packages, build a disposable multi-mod pack with the following commands.

```sh
stage=$(mktemp -d)
mkdir -p "$stage/mods/trough"
cp -R assets data src lib.blood marrow.blood package.blood "$stage/mods/trough/"
cp -R "$provider/marrow_sim_host" "$provider/marrow_sim_sched" "$stage/mods/"
marrow check "$stage/mods" --strict-wiring
marrow fuse "$stage/mods" --mc 26.4.1 --compile --check-sides -o "$stage/with-host.clot"
```

The server probes `pulse.sim.v1` (falling back to `blood_marrow.sim_sched_host.v1`) once per world on its first running tick. Look for `AFT_SCHEDULER=standalone` or `AFT_SCHEDULER=pulse`. In the second mode, stocking a trough produces `AFT_FIRST_HOSTED_WAKE` on the first validated batch. The provider supplies due IDs. Inventory, loaded state, deadlines and saves remain local. A failed call or invalid batch produces `AFT_SCHEDULER=failover` and resumes the independent schedule that same tick for the rest of the session.

## Evidence and limits

[Behavior notes](docs/behavior.md) distinguish measurements on the reference from port choices, limits and intentional differences. [Verification](docs/verification.md) includes live scenarios, repeatable commands, fault tests and a scheduler benchmark.

Blood code and tests are [MIT licensed](LICENSE). The block models, blockstate and translations come from the pinned CC0 Fabric materials. See [credits and source hashes](NOTICE.md) before redistributing.
