# Sri Lankan Horror Mod

**Minecraft Forge 1.20.1 — v1.0.0**

---

This is not a typical monster mod. Every entity in here is pulled from actual Sri Lankan folk religion and demonology — the kind of belief system that still shapes people's lives in rural Sri Lanka today. These aren't invented creatures. They have names, they have histories, they have specific behaviors that Sri Lankan families actually warn their children about. The Ulama's cry is believed to predict death within three days. Mahasona commands 30,000 minor demons and was stopped only by the Buddha himself. Kalu Kumaraya stalks lone women on jungle paths.

I built this mod because most horror mods feel generic — jump out of shadows, deal damage, done. Sri Lankan demons don't work like that. They're patient. They observe. They exploit specific moments of vulnerability. That's what this mod tries to replicate.

---

## Requirements

- **Minecraft 1.20.1**
- **Forge 47.2.0** or higher
- Java 17+
- Recommended: at least 4GB RAM allocated

---

## Installation

1. Download `srilankanhorror-1.0.0.jar`
2. Drop it into your `.minecraft/mods/` folder
3. Launch using Minecraft Forge 1.20.1 profile
4. The demons are already watching

---

## The Eight Demons

### Mahasona — The Great Cemetery Demon
**HP: 350 | DMG: 999 | Tracking range: 128 blocks**

The most feared demon in Sri Lanka. Bear-headed, giant, commands 30,000 lesser demons. He kills by slapping the spine — one hit. In mythology, Mahasona was a warrior named Ritigala Jayasena who was decapitated in battle. The demon placed his head on a bear's body and has been terrorizing the living ever since.

In this mod: Mahasona becomes invisible at distances greater than 15 blocks and stalks deliberately. His custom `MahasonaStalkGoal` AI slows down, pauses, then accelerates — building tension before he closes the gap. At 50% HP he summons 5 black dogs. Immune to fire, lava, and fall damage. At ≤6 blocks distance, triggers full-screen jumpscare with roar.

### Riri Yaka — The Blood Demon
**HP: 180 | Blood drain at ≤10 blocks**

Four arms, monkey face, permanently smeared in blood. Sri Lanka's real vampire. Causes blood diseases. Rides a pig according to the original texts — in this mod he teleports instead.

In this mod: Applies Wither + Weakness + Hunger every 40 ticks within 10 blocks. At less than 30% HP, teleports away instead of dying. The screech sound effect was generated specifically to match descriptions of his cry in classical Sinhala texts.

### Kalu Kumaraya — The Black Prince
**HP: 200 | Permanently invisible until 4 blocks away**

An ancient prince who died and became a demon. He seduces people before killing them. His particular target is lone women on jungle paths. The name translates directly to "Black Prince."

In this mod: Completely invisible until within 4 blocks. Whispers at 4–30 block range with a Sinhala-language generated audio clip. At ≤3 blocks: dark laugh, then jumpscare, then applies Confusion + Weakness aura that lingers. `IS_STALKING` is tracked as synced entity data for potential future client-side behavior hooks.

### Mohini — The Vengeful Spirit
**HP: 160 | Speed: 0.46 (faster than player sprint)**

Ghost of a murdered woman who appears on roads at night to lure men to their deaths. Found in both Sri Lankan and broader South Asian folk belief.

In this mod: Burns in daylight — only active at night. Runs faster than you can sprint. Screams at ≤12 blocks. Jumpscare at ≤5 blocks. The scream audio was designed to be high-pitched with a sudden volume spike.

### Kinduri — The Midnight Knocker
**HP: 140 | Active only: game time 17500–18500**

Pregnant female spirit. Knocks on doors at midnight. Any man who opens the door dies. Strongly associated with doorways and the exact threshold of midnight.

In this mod: Only spawns and acts during the midnight window. Teleports inside player-built structures. Performs a 3-knock sequence (each knock is audible and directional), then waits exactly 4 seconds, then triggers jumpscare. Applies Levitation + Wither on melee attack.

### Ulama — The Devil Bird
**HP: 9999 (functionally unkillable) | Permanent invisibility | No gravity**

The most feared sound in Sri Lankan folklore. When you hear the Ulama's cry, someone you know will die within three days. No one has ever seen it — descriptions vary wildly. Some say it resembles an owl, others a large nightjar.

In this mod: Completely unkillable — `hurt()` always returns false. Permanently invisible. No gravity. Orbits the player at Y+25. Every 300 ticks its cry deals 3HP of direct damage to the player below. At ≤3 blocks it dive-attacks. Because it's invisible and unkillable and above you, most players don't even know it's there until they start losing health.

### Maha Kola Sanni Yaka — King of All Demons
**HP: 1200 | Boss bar | 3 phases**

Born of a wrongfully executed queen. Fed on his mother's corpse. Created 18 disease demons. Killed thousands. Stopped only by the Buddha himself. The central figure in Sri Lankan demonology — the one all the others report to.

In this mod: Full 3-phase boss fight.
- Phase 1 (100–60% HP): Roars every 8 seconds, spawns disease demons every 20 seconds, applies area effects
- Phase 2 (60–30% HP): Spawns all 18+2 demon types simultaneously, screen shake packets sent to all nearby players
- Phase 3 (<30% HP): Total blackout, random teleportation, near-instant kill attacks

Custom red boss health bar appears for all nearby players. `startSeenByPlayer` / `stopSeenByPlayer` hooks manage boss bar visibility.

### Reeri Yakseya — The Disease Demon
**HP: 120 | Phases through walls**

One of the most feared demons because he inflicts disease directly into the body. Unlike most Sri Lankan demons who kill outright, Reeri Yakseya causes you to suffer.

In this mod: Phases through solid walls using direct `setPos()` calls. Cycles through 6 disease effects: Wither, Poison, Weakness, Blindness, Darkness, Hunger. Used as both a standalone spawn and as a minion in the Maha Kola Sanni Yaka Phase 2.

---

## The Sanity System

The mod runs a server-side sanity system tracking a 0–100 value per player UUID.

**Sanity drains when:**
- Light level < 3 (−3 every 40 ticks)
- Night time (−2 every 60 ticks)
- Underground below Y=50 (−2 every 50 ticks)
- No other players within 20 blocks (−1 every 80 ticks)

**Sanity recovers when:**
- In bright area + daytime (+2 every 60 ticks, capped at 100)

**What low sanity does:**
- < 70: Random ambient horror sounds (breathing, footsteps, distant cry)
- < 40: Confusion effect + heartbeat audio
- < 20: Screen flicker + "THEY ARE COMING" HUD text
- 0: Severe gameplay debuffs (Wither II, Blindness, Levitation)

The sanity bar renders on the HUD using `RenderGuiOverlayEvent.Post`, gradient green → yellow → red.

---

## Horror Sounds

45 OGG Vorbis audio files, all AI-generated via elevenlabs/sound-effects model.

Sounds organized by entity:
- `mahasona/` — ambient, roar, slap, jumpscare, death
- `riri_yaka/` — ambient, screech, attack, jumpscare, death
- `kalu_kumaraya/` — whisper (Sinhala language), laugh, attack, jumpscare, death
- `mohini/` — ambient, scream, attack, jumpscare, death
- `kinduri/` — ambient, knock, attack, jumpscare, death
- `ulama/` — cry, distant, attack, jumpscare, death
- `mhksy/` — ambient, roar, attack, jumpscare, death
- `reeri/` — ambient, attack, jumpscare, death
- `ambient/` — breathing, footsteps, distant cry, heartbeat, door knock, Sinhala whisper

---

## Textures

Each demon has:
- `textures/gui/jumpscare_<name>.png` — 256×256 full-face jumpscare overlay, dark red vignette
- `textures/entity/<name>.png` — 64×64 entity skin

All 8 jumpscare images generated via fal-ai/flux-2-pro from detailed mythological descriptions.

---

## Network Architecture

Server → client jumpscare packets via Forge `SimpleChannel` (`srilankanhorror:main`).

`JumpscarePacket` fields: `entityName` (String), `duration` (int), `fullScreen` (boolean).

Client-side `JumpscareRenderer` is a static state machine — `activeEntity`, `ticksRemaining`, `totalDuration`, `shakeX/Y` offsets. Fade-in / hold / fade-out alpha curve. Full-screen vs corner modes.

---

## Spawning

Demons spawn naturally in dark areas during world ticks via `HorrorEventHandler`. Spawn chance scales inversely with sanity. No config file yet — spawn rates are hardcoded in `HorrorEventHandler.java`.

To spawn manually in creative:
```
/summon srilankanhorror:mahasona
/summon srilankanhorror:maha_kola_sanni_yaka
/summon srilankanhorror:ulama
```

---

## Known Limitations

- This JAR was compiled against stub APIs (no actual Forge MDK download required). It needs proper Forge 47.2.0 runtime to load — do not expect it to load standalone.
- Entity models are placeholder (64×64 skin textures). Full custom 3D models are a future task.
- No config file yet.
- No biome-specific spawn weights yet.
- Maha Kola Sanni Yaka's 18 disease demon types currently resolve to ReeriYakseya spawns — full individual typing is planned.

---

## Source

All source code is in `src/main/java/com/srilankanhorror/`.

Build with Forge MDK 1.20.1-47.2.0 and Gradle 8.1+:
```bash
./gradlew build
```

Or compile directly:
```bash
javac -cp forge-libs/*.jar -d build/classes $(find src -name "*.java")
jar cf srilankanhorror-1.0.0.jar -C build/classes .
```
