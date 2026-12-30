# Verification

The tests target Minecraft Java 26.4.1, [Marrow 0.3.25](https://github.com/MarrowMC/marrow/releases/tag/v0.3.25) and Blood 0.0.26. All live jobs use disposable worlds. The reference observations in [Behavior](behavior.md) came from separate Fabric 1.20.1 runs. No captured worlds or game images are part of this project.

## Section reload regression in 0.1.1

The [reload matrix generator](../tests/section-reload.py.txt) targets Marrow 0.3.26. It stocks 256 troughs at Y = 200 across 16 chunks, removes the source hoppers, verifies that all chunks unload, then reloads them while frozen or running. The test samples one inventory per chunk and counts the full output of the hoppers below. The expected total is 1,024 wheat. On v0.1.0 the sampled troughs still showed level 1. The standalone frozen run recovered 512 wheat and the running server with the optional host recovered 640. The exact shortfall depends on section arrival order.

The [SimHost tests](../src/host/reload_tests.blood) model a temporarily unavailable section by changing the simulated build height. They check that saving a different row keeps the hidden inventory and XP intact. Only a confirmed trough publishes a slot and starts a new deadline. A missing section gets up to 20 more server frames, even while frozen. After that the row stays in storage without polling until a chunk reload, block update or interaction. Confirmed air and replacement blocks retire stale records. The save format is unchanged. This fix cannot restore records already overwritten by an earlier version.

## Dedicated servers

The [server scenarios](../tests/server-matrix.json.txt) check game state using commands and scoreboards. A success message is emitted only when its conditions hold. The jobs require those messages and disallow exceptions, traps, command errors, the wrong scheduler and unexpected failover.

| Scenario | Checks |
| --- | --- |
| Walking | Freeze and step, then an unobstructed approach. In one run a cow walked from x = 14.5 to x ≈ 8.78 at a trough centered on x = 8.5. Cow, pig, sheep and chicken entered love mode. A blocked cow, baby, adult on cooldown, disabled-AI cow and pig offered wheat did not. Removing the wall let the blocked cow feed. Hopper extraction checked all six remaining stacks. |
| Breeding | Two adults started at an empty trough. Supplying four wheat produced one calf, both parents on cooldown and two wheat remaining after another 600 ticks. |
| Restart | Hoppers recovered 1, 15, 16, 31, 32, 47, 48 and 64 wheat in separate bins, plus a named pickaxe with damage 37. Comparators read 1, 4, 4, 7, 8, 11, 11 and 15 for the wheat and 15 for the pickaxe, both before and after restarting the process. All nine signals cleared on extraction. A control barrel stayed at 1. Breaking a separate empty trough released its 21 saved XP. |
| Unload | The game confirmed that a negative-coordinate chunk was unloaded before and after a measured interval of at least 2,200 ticks. On reload the cow was still on cooldown, all 16 wheat remained and the same trough accepted and returned three carrots. |
| Removal | A normal destroy dropped one trough and four wheat with exactly two item entities. A merged XP orb returned 21 points. A replacement started empty. |
| Replacement | Replacing a filled trough with stone returned three carrots. A new trough at the same spot had no inventory to extract. |
| Crowd | 160 troughs each received one wheat. A cow stayed out of love while frozen, then ate after stepping. Extracting the rest and counting all wheat drops gave 159. |
| Side hoppers | Two hoppers filled separate troughs from the side in three rounds. At 16, 31 and 32 wheat the signals were 4, 7 and 8. At 1, 8 and 16 snowballs the signals were 1, 8 and 15. Both readings changed between the first two rounds while the respective hay levels stayed at 2 and 1. Hoppers below recovered all 32 wheat and 16 snowballs. Both signals returned to zero. |

For optional scheduling, the real host and library are staged as separate packages as described in the [build guide](../README.md). A hosted test requires a successful `AFT_FIRST_HOSTED_WAKE` and the hosted startup marker, including after a restart. All eight scenarios passed both standalone and with the optional provider, for 16 successful dedicated server jobs. Each mode started nine server processes including the restart. The hosted runs logged nine first wakes and no failovers. In the unload case the cow started with 2,100 ticks of cooldown and still had over 1,900 after returning. The hosted restart logged a new first wake in the new process.

Two more restart jobs changed the pack between processes. One enabled the provider after saving and the other removed it. Both restored the eight wheat inventories, the tool with its components, all nine comparator readings and 21 XP. Each process had to log its own scheduling mode. Only the hosted process could emit a first wake.

On a slower Linux server the restart, unload, removal, replacement and crowd scenarios also passed with longer command delays and extra game-time queries between sprints. The unload interval there was 2,880 ticks, and the cow had 1,816 ticks of cooldown left.

The full comparison and pack switches used the first pair of local snapshots below. A second pair also passed the breeding, restart and unload scenarios with all four expected first wakes. Both pairs use the v1 service through the same consumer code.

| Host | Scheduler | Combined SHA-256 |
| --- | --- | --- |
| 0.1.0 | 0.2.0 | `e203659e94f003329a379a7a79a398c6d7e97b2e82f61a5c21ca67606b713049` |
| 0.2.0 | 0.3.0 | `fd03ef01ed105be1a80a571295d1b05c38178ce9124ea6d83595e8b53516ffd0` |

To compare a candidate snapshot, run the command below from its parent directory with GNU tools.

```sh
find marrow_sim_host marrow_sim_sched -type f -print | LC_ALL=C sort | xargs sha256sum | sha256sum
```

A separate fault-injection run used a temporary test service in a live dedicated server. It accepted one wake, then refused the next request. The log showed a first wake, the injected refusal and one local failover. Two cows still bred and two of four wheat remained. This fixture is separate from the real provider and is not installed with the mod. The in-repository [service tests](../src/host/scheduling_tests.blood) independently cover errors and malformed replies using SimHost.

## Clients

Six [single-player scenarios](../tests/client-matrix.json.txt) exercised crafting and recipe unlock, placement and all five visual states, hopper transfer, walking and feeding, XP collection and claim, inventory gestures, forced closure and cursor refunds. They require strict input, strict logs, zero dropped commands and nonblank screenshots. The scenarios allow the offline launcher's profile and Realms lookup failures.

In the [feeding scenario](../tests/e2e/journey.json.txt) a player shift-clicked 16 wheat into the trough. A cow was summoned six blocks away while the game was frozen. After 20 stepped ticks the cow had moved closer, remained outside eating range and was still out of love. The wheat still showed level 2. After 70 more ticks the cow was in love and the trough showed level 1. A hopper then recovered exactly 15 wheat. The same 49 checks passed on the integrated server in each mode. The hosted run logged its first wake after the player supplied food.

The [multiplayer test](../tests/multiplayer-matrix.json.txt) opens the same trough on two separate clients. Both try to take 61 stone. One player received 61 and the other received none, with no item entities spilled. Both then saw the same custom name and durability for a pickaxe sent through the trough. Only the recipient had the tool, with damage 74 and the exact name preserved. The clients completed 72 and 40 steps with zero traps.

A visual review compared native widgets to the pinned game at GUI scale 2. It found a missing backdrop and drag projection, then a stale count shadow on an occupied slot. The follow-up review cleared those issues. An additional live exact-limit capture showed the white 64 at the same 120 foreground pixel positions as the original. In the over-capacity case those 120 pixels were yellow. A 60-item split showed 30 and 30 with no cursor. These comparisons used 960 × 600 and 1280 × 720. A separate 961 × 601 multiplayer run also passed. The panel remained centered with a one-pixel difference between opposite margins.

The first 78 [menu steps](../tests/e2e/menu.json.txt), through the `AFT_PAINT` check, also passed with `options.guiScale` set to 1 and 3. Each run captured 18 frames and checked the final left and right splits. At 1280 × 720 each scale placed the top left corner at the rounded-down half of the available space on both axes. All 144 sampled edges of the player slots matched the expected bevel colors at each scale. These extra runs checked the port's scaling. The reference comparison was at scale 2.

## Repeat the live runs

The scenario files contain JSON. The `.txt` suffix keeps test inputs separate from game assets and executable package sources. Run these examples from the repository root with a configured Marrow Fleet and `jq`. Choose a host that supports the requested job. The multiplayer case uses a Linux software renderer. Set `FLEET_HOST` to the selected host name. The dedicated tests use console commands with wall-clock delays. On a heavily loaded server, increase `cmd_delay_sec` so each tick sprint can finish before the next command. The scenarios check that input hoppers have emptied before removal and measure unloaded time using the game clock.

```sh
work=$(mktemp -d)
cp -R tests/e2e "$work/"
for kind in server client multiplayer
do
  jq --arg h "$FLEET_HOST" --arg mod "$PWD" \
    '.jobs[] |= (.hosts=$h | .mod=$mod)' \
    "tests/$kind-matrix.json.txt" > "$work/$kind.json"
  marrow-fleet matrix "$work/$kind.json" --schedule queue --max-concurrency 1 \
    --out-dir "$work/$kind-results"
done
```

For the hosted server matrix, reuse `$stage/mods` from the optional build and require the hosted markers. To repeat the hosted client comparison, use the same filter on `tests/client-matrix.json.txt`, selecting only the `trough-journey` job.

```sh
jq --arg h "$FLEET_HOST" --arg mod "$stage/mods" '
  def require_host:
    map(sub("AFT_SCHEDULER=standalone"; "AFT_SCHEDULER=marrow-sim-host"))
    + ["AFT_FIRST_HOSTED_WAKE"];
  def forbid_local:
    map(sub("AFT_SCHEDULER=marrow-sim-host"; "AFT_SCHEDULER=standalone"));
  .jobs[] |= (
    .hosts=$h | .mod=$mod |
    .expect_logs |= require_host | .forbid_logs |= forbid_local |
    if .restart then
      .restart_expect_logs |= require_host | .restart_forbid_logs |= forbid_local
    else . end
  )' tests/server-matrix.json.txt > "$work/hosted.json"
marrow-fleet matrix "$work/hosted.json" --schedule queue --max-concurrency 1 \
  --out-dir "$work/hosted-results"
```

To switch modes across a restart, use the two generated server matrices on the same host. Each job uses a separate disposable world.

```sh
jq -s '
  def restart: .jobs[] | select(.name=="trough-restart");
  def switch($from;$to;$name):
    $from | .name=$name | .stage1_expect_logs=.expect_logs | .stage1_forbid_logs=.forbid_logs |
    del(.expect_logs,.forbid_logs) | .restart_mod=$to.mod |
    .restart_expect_logs=$to.restart_expect_logs | .restart_forbid_logs=$to.restart_forbid_logs;
  (.[0] | restart) as $local | (.[1] | restart) as $host |
  {schedule:"queue",max_concurrency:1,jobs:[
    switch($local;$host;"trough-enable"),
    switch($host;$local;"trough-disable")
  ]}
  ' "$work/server.json" "$work/hosted.json" > "$work/switch.json"
marrow-fleet matrix "$work/switch.json" --schedule queue --max-concurrency 1 \
  --out-dir "$work/switch-results"
```

## Local checks

Use the [build commands](../README.md) for strict wiring, sandbox, asset, test, pack and side checks. On Linux, extracting both archives into a clean directory and fusing them with the same toolchain reproduced the standalone build byte for byte. `marrow inspect` verified both compiled digests and the source archive. The standalone artifact contained one mod, 16 assets, one registered item, one block and one state property. The full suite contains 33 Blood tests. Four pure tests can run without the SDK. The other tests include simulated service errors, truncated frames, stale sessions, failed saves and rollback. A seeded test applies 6,144 mixed survival gestures and checks both item conservation by component variant and the proposed transfer plan.

To run Blood check, lint and tests directly, use a disposable copy of the matching SDK. Set `MARROW_SDK` to its root. This leaves the installed workspace untouched.

```sh
work=$(mktemp -d)
cp -R "$MARROW_SDK" "$work/sdk"
mkdir "$work/sdk/trough"
cp -R lib.blood package.blood marrow.blood src "$work/sdk/trough/"
(
  cd "$work/sdk"
  sed -i '/members: \[/a\        "trough",' workspace.blood
  sed -i 's@"marrow.blood"@"trough/marrow.blood"@' trough/package.blood
  blood check trough
  blood lint trough
  BLOOD_NO_VERDICT_CACHE=1 blood test trough
)
```

The strict native fuzzer completed 125,000 steps on the standalone build and another 125,000 steps on each of the two combined builds with zero traps and no reported violations. Three separate Fleet fuzz jobs each exercised the block for 10,000 steps using the automatic oracle with zero traps or violations. To repeat it, set `MARROW_LIB` to the matching runtime library and use the compiled output from the build guide. Run the same command on the hosted build to exercise both packages together. Fuzzing uses a simulated host and cannot establish live pathfinding, rendering or service activation.

```sh
marrow fuzz --clot "$out/trough.clot" --dll "$MARROW_LIB" --seed 123009 \
  --block animal_feeding_trough:feeding_trough --runs 500 --steps 250 \
  --fault-rate 0.1 --oracle strict --json
```

## Scheduler benchmark

[The benchmark](../tests/bench/compare.blood.txt) compares the standalone active list with a simple contiguous table of 1,000 deadlines. Each emits due IDs into a reusable vector. A test compares the IDs on every tick for 300 ticks in each population. These timings are medians from one local optimized build, in nanoseconds per 100 ticks, with 15 samples per case.

| Stocked out of 1,000 | Active list | Simple table |
| --- | ---: | ---: |
| 0 | 17.77 | 21,092 |
| 10 | 683.6 | 21,031 |
| 1,000 | 56,926 | 23,766 |

The active list avoided scanning empty slots. The table was faster at full occupancy. The comparison raises the work cap to 1,000 so both paths emit identical batches. It excludes setup, entity queries, host calls and rendering. It measures neither server tick rate nor the optional service's speed.

```sh
bench=$(mktemp -d)
printf '%s\n' 'Package { name: "animal_feeding_trough", caps: [] }' > "$bench/package.blood"
cp src/core/deadlines.blood src/core/rounds.blood src/core/farm.blood "$bench/"
cp tests/bench/compare.blood.txt "$bench/compare.blood"
(
  cd "$bench"
  blood test .
  blood bench --samples 15 --warmup-ms 100 --min-ms 100 .
)
```
