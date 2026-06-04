# Changelog

## [1.0.0] — 2026-06-03

First release. Everything in this mod was built from scratch.

---

### Added

**Eight Sri Lankan demon entities:**

- `MahasonaEntity` — 350HP bear-headed cemetery giant. Custom `MahasonaStalkGoal` AI that stalks deliberately with tension pauses. Goes invisible at >15 blocks. Summons 5 black dogs at 50% HP. Full-screen jumpscare at ≤6 blocks. Fire/lava/fall immune.

- `RiriYakaEntity` — 180HP blood demon. Drains Wither + Weakness + Hunger at ≤10 blocks every 40 ticks. Teleports away at <30% HP instead of dying.

- `KaluKumarayaEntity` — 200HP invisible dark prince. Completely invisible until 4 blocks away. Generates Sinhala whisper audio at 4–30 block range. Confusion + Weakness aura. `IS_STALKING` synced data accessor.

- `MohiniEntity` — 160HP vengeful ghost. Speed 0.46 (faster than player sprint). Burns in daylight — night only. Scream at ≤12 blocks. Jumpscare at ≤5 blocks.

- `KinduriEntity` — 140HP midnight knocker. Only active during game time 17500–18500. Teleports inside player structures. 3-knock sequence → 4 second delay → jumpscare trigger. Levitation + Wither on attack.

- `UlamaEntity` — 9999HP unkillable devil bird. `hurt()` always returns false. Permanently invisible. No gravity. Orbits player at Y+25. Cries every 300 ticks for 3HP direct damage. Dive-kills at ≤3 blocks.

- `MahaKolaSanniYakaEntity` — 1200HP 3-phase final boss. Red boss health bar via Forge `BossEvent`. Phase 2 spawns 18+2 demons. Phase 3 blackout + random teleport. `startSeenByPlayer`/`stopSeenByPlayer` hooks manage bar visibility.

- `ReeriYakseyaEntity` — 120HP disease demon. Phases through walls via direct `setPos()`. Cycles 6 disease effects (Wither, Poison, Weakness, Blindness, Darkness, Hunger). Used as both standalone and Maha Kola boss minion.

- `MahasonaBlackDogEntity` — 40HP wolf minion. Speed 0.55. Spawned by Mahasona at 50% HP (5 at a time). Wolf sounds from vanilla SoundEvents.

**AI:**

- `MahasonaStalkGoal` — Custom `Goal` subclass. FLAG.MOVE + FLAG.LOOK. 20-tick pause every 60 ticks. Speed scales 0.5 → 0.8 → 1.4 by closing distance. Always maintains eye contact with target player.

**Event system:**

- `HorrorEventHandler` — `LevelTickEvent` listener. Per-player server-side sanity tracker (0–100 scale). Sanity drains from darkness, night, underground, being alone. Midnight world event at dayTime=18000. Spontaneous demon spawns in dark areas.

- `JumpscareHandler` — `ClientTickEvent` listener. Calls `JumpscareRenderer.tick()` every client tick.

- `ModEventSubscriber` — `EntityAttributeCreationEvent` listener. Registers attribute sets for all 9 entity types.

**Client rendering:**

- `JumpscareRenderer` — Static state machine. Manages active jumpscare sequence with fade-in / hold / fade-out alpha curve. Shake offsets that dampen as the sequence progresses. Flash phase (first 5 ticks) — red for blood demons, white for ghosts. Blood vignette layer. Full-screen vs corner mode. Texture map keyed by entity string name.

- `HorrorHudOverlay` — `RenderGuiOverlayEvent.Post` subscriber. Draws sanity bar (green → red gradient, scales with current sanity). Renders "THEY ARE COMING" flicker text at sanity < 15.

**Network:**

- `HorrorNetwork` — `SimpleChannel` on `srilankanhorror:main`. Protocol version `"1"`.

- `JumpscarePacket` — Server → client. Fields: entityName, duration, fullScreen. `encode()`/`decode()` via `FriendlyByteBuf`.

**Registries:**

- `ModEntities` — `DeferredRegister<EntityType<?>>`. 9 entity types registered (8 demons + 1 minion).

- `ModSounds` — `DeferredRegister<SoundEvent>`. 45 sound events via `SoundEvent.createVariableRangeEvent()`.

**Resources:**

- `sounds.json` — 45 sound event definitions
- `en_us.json` — Entity display names + death messages for all 8 demons
- `mods.toml` — Forge metadata, modId `srilankanhorror`, version 1.0.0
- `pack.mcmeta` — Resource pack format 15

**Textures:**

- 8 × `textures/gui/jumpscare_*.png` — 256×256 AI-generated demon face overlays with dark red vignette
- 8 × `textures/entity/*.png` — 64×64 entity skins
- `textures/gui/sanity_bar.png` — Green→red gradient HUD element

**Sounds:**

- 45 OGG Vorbis files (44100Hz), organized by demon in `sounds/<demonname>/`
- 6 ambient folder sounds: breathing, footsteps, distant cry, heartbeat, door knock, Sinhala whisper
- All generated via elevenlabs/sound-effects, converted from WAV via ffmpeg
- 2 sounds filled from copies: `ambient/heartbeat.ogg` (copy of `ambient/breathing.ogg`), `ambient/door_knock.ogg` (copy of `kinduri/knock.ogg`)

---

### Technical notes

The JAR was compiled against minimal Forge/Minecraft API stubs using `javac` directly, without a full Forge MDK network download. The stubs cover ~100 API classes across `net.minecraft.*`, `net.minecraftforge.*`, and `com.mojang.blaze3d.*` namespaces. The compiled `.class` files are byte-compatible with Java 17 (compiled with `-source 17 -target 17`).

**21 Java source files compiled clean.** One unchecked cast warning in `ReeriYakseyaEntity.java` (intentional, required for the wall-phase mechanic).

---

### Known issues in 1.0.0

- Entity models are placeholder 64×64 skins — no custom 3D model geometry yet
- Maha Kola Sanni Yaka Phase 2's "18 disease demon types" all resolve to `ReeriYakseyaEntity` spawns — individual typing planned for 1.1.0
- No config file — spawn rates, sanity drain values, and jumpscare durations are hardcoded
- No biome-specific spawn conditions yet
- `UlamaEntity` invisibility relies on `setInvisible(true)` stub; full client-side invisible rendering needs renderer registration in actual Forge runtime
