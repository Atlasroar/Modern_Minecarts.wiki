# Change history and methodology

[Home](Home) | [Rail mechanics](Rail-mechanics) | [Mixins](Mixins-and-compatibility)

This index covers all **21 merged repository PRs through the documented release**. Each link opens the primary change discussion/diff. Validation below is attributed to the PR record; historical test projects are not current test coverage.

## Complete PR index

| PR | Release | Why / approach | Evidence or limitation |
| --- | --- | --- | --- |
| [#1 Integrate Copper Rails](https://github.com/Atlasroar/Modern_Minecarts/pull/1) | 1.2.1 | Adopt Copper-Rails speed behavior and uphill tuning without replacing crossing behavior | Five temporary GameTests reported passing |
| [#2 Restore Swift accelerator](https://github.com/Atlasroar/Modern_Minecarts/pull/2) | 1.2.2 | Restore legacy rail registration/resources; copper-like cap and ascending cap | Eight GameTests reported passing; Swift name later replaced |
| [#3 Directed Powered Rail](https://github.com/Atlasroar/Modern_Minecarts/pull/3) | 1.2.3 | Rename Swift IDs/resources; one-way launch, reversal and transforms | Fourteen GameTests reported passing; placement/visual corrections followed |
| [#4 Directed textures](https://github.com/Atlasroar/Modern_Minecarts/pull/4) | 1.2.4 | Replace inactive/powered textures with supplied assets | Byte equality and fourteen GameTests reported |
| [#5 Directed transparency](https://github.com/Atlasroar/Modern_Minecarts/pull/5) | 1.2.5 | Register cutout rendering; remove standalone testmod from project | Build/JAR inspection; historical GameTests no longer present |
| [#6 Mixed rail power](https://github.com/Atlasroar/Modern_Minecarts/pull/6) | 1.2.6 | Share propagation helper across vanilla/copper/waxed/directed rails | Temporary mixed-rail GameTests and build reported |
| [#7 Rider movement](https://github.com/Atlasroar/Modern_Minecarts/pull/7) | 1.2.7 | Send rider axes on 1.20.1; project intent along track and avoid active-steering braking | Build; velocity fallback retained |
| [#8 Datapack recipes](https://github.com/Atlasroar/Modern_Minecarts/pull/8) | 1.2.8 | Replace yield serializer/config with vanilla recipe JSON | Build and recipe parsing reported |
| [#9 Mod Menu screen](https://github.com/Atlasroar/Modern_Minecarts/pull/9) | 1.2.9 | Optional entrypoint, native sliders/buttons, properties persistence and failure UI | Build, metadata and JAR inspection reported |
| [#10 README accuracy](https://github.com/Atlasroar/Modern_Minecarts/pull/10) | Documentation | Distinguish recipe data from config; credit Kipama and disclose AI assistance | Documentation diff check |
| [#11 Powered rail defaults](https://github.com/Atlasroar/Modern_Minecarts/pull/11) | 1.3.0 | Set powered cap to 1.0 and migrate old default while retaining customized values | Build reported |
| [#12 Kilt hooks](https://github.com/Atlasroar/Modern_Minecarts/pull/12) | 1.3.1 | Replace movement overwrite with targeted handling to preserve Kilt injection sites | Build only; no live Kilt verification; later reverted |
| [#13 Kilt rail speed](https://github.com/Atlasroar/Modern_Minecarts/pull/13) | 1.3.2 | Optional `getMaxSpeedWithRail` integration | Source analysis/build, no Kilt runtime; later removed |
| [#14 Kilt cart cap](https://github.com/Atlasroar/Modern_Minecarts/pull/14) | 1.3.3 | Override separate `getCurrentCartSpeedCapOnRail` path | Source analysis/build; user still reported clamp; later removed |
| [#15 Kilt flag timing](https://github.com/Atlasroar/Modern_Minecarts/pull/15) | 1.3.4 | Remove dependency on when `isOnRail()` is set | Hypothesis from code/logs, build; later reverted |
| [#16 Remove Kilt / placement](https://github.com/Atlasroar/Modern_Minecarts/pull/16) | 1.3.5 | User-directed rollback to 1.3.0 movement; remove Kilt metadata; face-directed placement | Build and comparison with 1.3.0 movement |
| [#17 Four facing directions](https://github.com/Atlasroar/Modern_Minecarts/pull/17) | 1.3.6 | Explicit east/south forward and west/north reversed mapping | Compilation and mapping inspection |
| [#18 Reversed visuals](https://github.com/Atlasroar/Modern_Minecarts/pull/18) | 1.3.7 | Render reverse markings with rotations/opposite raised models | Build and all 24 blockstate/model combinations |
| [#19 Southbound visuals](https://github.com/Atlasroar/Modern_Minecarts/pull/19) | 1.3.8 | Correct forward N/S's north-looking marking to south | Build and powered/reversed north/south variants |
| [#20 Porting Lib injection](https://github.com/Atlasroar/Modern_Minecarts/pull/20) | 1.3.9 | Lower movement mixin priority to allow default-priority injection into overwrite | Same-site stand-in reproduced old failure and passed at 900; later actual-pack launch |
| [#21 Furnace speed setting](https://github.com/Atlasroar/Modern_Minecarts/pull/21) | 1.3.10 | Wire engine cap end-to-end; prevent load floor overriding lower cap | Build, pure-logic cap regression; subsequent maintainer gameplay confirmation |

Release links follow the form [v1.3.10-1.20.1](https://github.com/Atlasroar/Modern_Minecarts/releases/tag/v1.3.10-1.20.1). The PR and release are different artifacts: merge establishes repository state; release attaches a playable build.

## Decision record: adopt behavior, preserve crossing

The integration did not import every Copper-Rails class blindly. [PR #1](https://github.com/Atlasroar/Modern_Minecarts/pull/1) mapped speed behavior into existing tuning/mixins, kept the current crossing boundary and added focused GameTests. This reduced duplicate rail implementations while respecting the requested crossing exception.

Current crossings are still selected from incoming motion rather than wholesale replaced by copper rail mechanics. The mod also retains inherited furnace/train systems that are not introduced by Copper-Rails integration.

## Decision record: share redstone logic

Different rail identities previously interrupted power traversal. [PR #6](https://github.com/Atlasroar/Modern_Minecarts/pull/6) centralized neighbor validation and reused vanilla recursive traversal through an invoker.

The methodology was to widen compatible rail types while preserving distance, axis and powered-state constraints, rather than allow unlimited propagation. This is an example of extracting shared policy without removing vanilla guardrails.

## Decision record: recipes belong in data

Configuration-based recipe yields require a custom serializer and compete with standard datapack overrides. [PR #8](https://github.com/Atlasroar/Modern_Minecarts/pull/8) removed that path and used vanilla serializers.

The resulting extension surface is the recipe resource ID, not a Java API or yield property. Pack authors can replace one recipe without modifying the mod, and malformed resources report through Minecraft's normal loading diagnostics.

## Decision record: orientation has two independent layers

The Directed Rail issue was not one fix repeated:

1. [PR #17](https://github.com/Atlasroar/Modern_Minecarts/pull/17) corrected logical cardinal-direction state mapping.
2. [PR #18](https://github.com/Atlasroar/Modern_Minecarts/pull/18) corrected reverse arrow visuals.
3. [PR #19](https://github.com/Atlasroar/Modern_Minecarts/pull/19) corrected the southbound forward visual.

The engineering lesson is to test both computed travel vectors and model rotations for all powered/reversed/slope combinations. A passing Java direction switch does not prove that the texture arrow points the same way.

## Decision record: abandon unsupported Kilt experiment

The early Kilt approach preserved vanilla injection sites, then addressed two separate caps and an on-rail timing hypothesis. Compilation did not resolve the user's runtime speed clamp. The maintainer explicitly chose to stop supporting that combination.

[PR #16](https://github.com/Atlasroar/Modern_Minecarts/pull/16) restored the 1.3.0 movement implementation and removed experimental integration. The methodology recognizes a failed runtime approach rather than leaving unverified compatibility claims in documentation.

## Decision record: verify the exact Porting Lib injection rule

The fatal error contained both the injector and target merger priorities. [PR #20](https://github.com/Atlasroar/Modern_Minecarts/pull/20) addressed that exact Mixin rule, with a controlled same-site reproducer at priorities 1000 and 900.

This is stronger than only compiling a priority edit, but weaker than full-pack certification. Both kinds of evidence are recorded. The class-wide priority tradeoff is documented in [Mixins](Mixins-and-compatibility).

## Decision record: live furnace cap, bounded load floor

[PR #21](https://github.com/Atlasroar/Modern_Minecarts/pull/21) replaced a fixed engine cap with a live getter. Its meaningful wiring can be summarized as:

```text
properties load/save/apply
  -> furnaceMinecartSpeed getter
  -> MinecartTuning getter
  -> leading engine / linked furnace / tick-tail velocity cap
  -> Mod Menu slider + English label + README
```

The tightly coupled bug was a 0.2 load floor exceeding smaller configured limits:

```java
// Before: a low cap could be raised back to 0.2 under heavy load.
double previousFloor = 0.2D;

// Current policy: load slowdown must not increase the incoming speed cap.
double boundedFloor = Math.min(railSpeed, 0.2D);
```

This is an explanatory fragment using a caller-provided `railSpeed`, not a standalone compilation unit. Current regression checks span six caps and multiple cart/engine counts; see [Testing](Testing-and-troubleshooting) for exact numeric coverage. The change does not add stronger couplers.

## Maintaining this history

For each new PR, record the symptom, source-level cause, chosen intervention, affected surfaces, alternatives rejected, automated evidence and manual results. If a change is reverted, keep its historical entry and mark it superseded; do not rewrite failed hypotheses as proven current behavior.
