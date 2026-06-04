<div align="center">

![Sri Lankan Horror Mod](https://capsule-render.vercel.app/api?type=waving&color=0,1a0000,3d0000,6b0000&height=220&section=header&text=Sri%20Lankan%20Horror%20Mod&fontSize=52&fontColor=cc0000&animation=fadeIn&fontAlignY=40&desc=Minecraft%20Forge%201.20.1%20%E2%80%94%20Real%20Demons.%20Real%20Folklore.&descAlignY=65&descAlign=50)

[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-62B47A?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgo=)](https://www.minecraft.net/)
[![Forge](https://img.shields.io/badge/Forge-47.2.0+-E07B39?style=for-the-badge)](https://files.minecraftforge.net/)
[![Java](https://img.shields.io/badge/Java-17+-007396?style=for-the-badge&logo=java)](https://adoptium.net/)
[![Version](https://img.shields.io/badge/Version-1.0.0-cc0000?style=for-the-badge)](https://github.com/)
[![License](https://img.shields.io/badge/License-MIT-darkred?style=for-the-badge)](LICENSE)

<br>

<img src="https://readme-typing-svg.demolab.com?font=Creepster&size=24&duration=3500&pause=1200&color=CC0000&center=true&vCenter=true&width=700&lines=8+Demons+from+actual+Sri+Lankan+demonology.;Patient.+Observant.+They+exploit+vulnerability.;The+Ulama%27s+cry+means+someone+will+die.;Mahasona+commands+30%2C000+lesser+demons." alt="Typing SVG" />

</div>

---

This is not a typical monster mod. Every entity here is pulled from actual Sri Lankan folk religion and demonology — the kind of belief system that still shapes people's lives in rural Sri Lanka today. These aren't invented creatures. They have names, histories, and specific behaviors that Sri Lankan families actually warn their children about. The Ulama's cry is believed to predict death within three days. Mahasona commands 30,000 minor demons and was stopped only by the Buddha himself. Kalu Kumaraya stalks lone women on jungle paths.

I built this mod because most horror mods feel generic — jump out of shadows, deal damage, done. Sri Lankan demons don't work like that. They're patient. They observe. They exploit specific moments of vulnerability. That's what this mod tries to replicate.

---

## Requirements

- **Minecraft 1.20.1**
- **Forge 47.2.0** or higher
- Java 17+
- At least 4GB RAM allocated

---

## Installation

1. Download `srilankanhorror-1.0.0.jar`
2. Drop it into your `.minecraft/mods/` folder
3. Launch with the Minecraft Forge 1.20.1 profile
4. The demons are already watching

---

## The Eight Demons

<div align="center">
<img src="https://readme-typing-svg.demolab.com?font=Creepster&size=20&duration=2500&pause=900&color=8B0000&center=true&vCenter=true&width=600&lines=They+are+not+waiting+in+shadows.;They+are+watching+you+right+now." alt="Demons intro" />
</div>

---

### 🐻 Mahasona — The Great Cemetery Demon
> **HP: 350 · DMG: 999 · Tracking Range: 128 blocks**

The most feared demon in Sri Lanka. Bear-headed, giant, commands 30,000 lesser demons. One hit kills. In the original mythology, Mahasona was a warrior named Ritigala Jayasena who was decapitated in battle — a demon placed his head on a bear's body and he's been terrorizing the living ever since.

In this mod, his custom `MahasonaStalkGoal` AI slows down, pauses, then accelerates — building tension before he closes the gap. He's invisible beyond 15 blocks. At 50% HP he summons 5 black dogs. Immune to fire, lava, and fall damage. At 6 blocks or closer, full-screen jumpscare with roar.

---

### 🩸 Riri Yaka — The Blood Demon
> **HP: 180 · Blood drain at ≤10 blocks**

Four arms, monkey face, permanently smeared in blood. Sri Lanka's actual vampire. Causes blood diseases. The original texts say he rides a pig — in this mod he teleports instead.

Applies Wither + Weakness + Hunger every 40 ticks within 10 blocks. Below 30% HP he teleports away rather than dying. The screech was generated specifically to match descriptions of his cry in classical Sinhala texts.

---

### 👤 Kalu Kumaraya — The Black Prince
> **HP: 200 · Invisible until 4 blocks away**

An ancient prince who died and became a demon. He seduces people before killing them. His particular target is lone women on jungle paths. The name means "Black Prince."

Completely invisible until he's 4 blocks away. Whispers in Sinhala from 4–30 blocks out. At 3 blocks: dark laugh, jumpscare, then a Confusion + Weakness aura that lingers after he's gone. `IS_STALKING` is tracked as synced entity data for future client-side hooks.

---

### 👻 Mohini — The Vengeful Spirit
> **HP: 160 · Speed: 0.46 (faster than player sprint)**

Ghost of a murdered woman. Appears on roads at night to lure men to their deaths. Found in both Sri Lankan and broader South Asian folk belief.

Burns in daylight — night only. Faster than you can sprint. Screams at 12 blocks. Jumpscare at 5 blocks. The audio is high-pitched with a sudden volume spike.

---

### 🚪 Kinduri — The Midnight Knocker
> **HP: 140 · Active only: game time 17500–18500**

A pregnant female spirit who knocks on doors at midnight. Any man who opens the door dies. Strongly tied to doorways and the exact moment of midnight.

Only spawns during that window. Teleports inside player-built structures. Performs a 3-knock sequence (each knock is directional audio), waits exactly 4 seconds, then triggers the jumpscare. Applies Levitation + Wither on melee.

---

### 🦅 Ulama — The Devil Bird
> **HP: 9999 (functionally unkillable) · Permanent invisibility · No gravity**

The most feared sound in Sri Lankan folklore. When you hear the Ulama's cry, someone you know will die within three days. No one has ever actually seen one — descriptions range from owl to large nightjar.

`hurt()` always returns false. Permanently invisible. No gravity. Orbits the player at Y+25. Every 300 ticks its cry deals 3HP of direct damage to the player below. At 3 blocks it dive-attacks. Because it's invisible, unkillable, and above you, most players don't realize it's there until they start losing health for no apparent reason.

---

### 👑 Maha Kola Sanni Yaka — King of All Demons
> **HP: 1200 · Boss bar · 3 phases**

Born of a wrongfully executed queen. Fed on his mother's corpse. Created 18 disease demons. Killed thousands. Stopped only by the Buddha himself. Every other demon in Sri Lankan demonology reports to him.

Full 3-phase boss fight:

- **Phase 1 (100–60% HP)** — Roars every 8 seconds, spawns disease demons every 20 seconds, area effects
- **Phase 2 (60–30% HP)** — Spawns all 18+2 demon types simultaneously, screen shake packets sent to all nearby players
- **Phase 3 (<30% HP)** — Total blackout, random teleportation, near-instant kill attacks

Custom red boss bar visible to all nearby players. `startSeenByPlayer` / `stopSeenByPlayer` hooks manage visibility.

---

### 🦠 Reeri Yakseya — The Disease Demon
> **HP: 120 · Phases through walls**

One of the most feared because he inflicts disease directly into the body. Unlike most Sri Lankan demons who kill outright, Reeri Yakseya makes you suffer first.

Phases through solid walls via direct `setPos()`. Cycles through 6 effects: Wither, Poison, Weakness, Blindness, Darkness, Hunger. Used standalone and as a minion during Maha Kola Sanni Yaka's Phase 2.

---

## The Sanity System

<div align="center">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=15&duration=2000&pause=800&color=AA0000&center=true&vCenter=true&width=550&lines=Stay+in+the+light.+Stay+with+others.+Stay+above+ground." alt="Sanity hint" />
</div>

Server-side, tracked per player UUID, 0–100.

**Drains when:**
- Light level < 3 → −3 every 40 ticks
- Nighttime → −2 every 60 ticks
- Underground below Y=50 → −2 every 50 ticks
- No other players within 20 blocks → −1 every 80 ticks

**Recovers when:**
- Bright area + daytime → +2 every 60 ticks (capped at 100)

**What happens as it drops:**

| Sanity | Effect |
|--------|--------|
| < 70 | Random ambient sounds — breathing, footsteps, distant cry |
| < 40 | Confusion effect + heartbeat audio |
| < 20 | Screen flicker + `THEY ARE COMING` HUD text |
| 0 | Wither II, Blindness, Levitation |

HUD renders via `RenderGuiOverlayEvent.Post` — gradient from green → yellow → red.

---

## Horror Sounds

45 OGG Vorbis files, all AI-generated via ElevenLabs sound effects.

```
sounds/
├── mahasona/       ambient · roar · slap · jumpscare · death
├── riri_yaka/      ambient · screech · attack · jumpscare · death
├── kalu_kumaraya/  whisper (Sinhala) · laugh · attack · jumpscare · death
├── mohini/         ambient · scream · attack · jumpscare · death
├── kinduri/        ambient · knock · attack · jumpscare · death
├── ulama/          cry · distant · attack · jumpscare · death
├── mhksy/          ambient · roar · attack · jumpscare · death
├── reeri/          ambient · attack · jumpscare · death
└── ambient/        breathing · footsteps · distant cry · heartbeat · door knock · Sinhala whisper
```

---

## Textures

Each demon has a `256×256` full-face jumpscare overlay (dark red vignette) and a `64×64` entity skin. All 8 jumpscare images generated via `fal-ai/flux-2-pro` from detailed mythological descriptions.

---

## Network Architecture

Server → client jumpscare packets via Forge `SimpleChannel` (`srilankanhorror:main`).

`JumpscarePacket` fields: `entityName` (String), `duration` (int), `fullScreen` (boolean).

Client-side `JumpscareRenderer` is a static state machine: `activeEntity`, `ticksRemaining`, `totalDuration`, `shakeX/Y` offsets. Fade-in → hold → fade-out alpha curve. Supports full-screen and corner modes.

---

## Spawning

Demons spawn naturally in dark areas during world ticks via `HorrorEventHandler`. Spawn chance scales with how low your sanity is. No config file yet — rates are hardcoded.

Manual spawn in creative:

```bash
/summon srilankanhorror:mahasona
/summon srilankanhorror:maha_kola_sanni_yaka
/summon srilankanhorror:ulama
```

---

## Known Limitations

- Compiled against stub APIs — needs actual Forge 47.2.0 runtime to load. Won't run standalone.
- Entity models are placeholder 64×64 skins. Full 3D models are planned.
- No config file yet.
- No biome-specific spawn weights yet.
- Maha Kola Sanni Yaka's 18 disease demon types currently all resolve to ReeriYakseya — individual typing is planned.

---

## Build

Source is in `src/main/java/com/srilankanhorror/`.

```bash
# With Forge MDK 1.20.1-47.2.0 + Gradle 8.1+
./gradlew build

# Or directly
javac -cp forge-libs/*.jar -d build/classes $(find src -name "*.java")
jar cf srilankanhorror-1.0.0.jar -C build/classes .
```

---

<div align="center">

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0,6b0000,3d0000,1a0000,0&height=140&section=footer&text=They%20are%20already%20here.&fontSize=32&fontColor=cc0000&animation=fadeIn)

*Built with respect for Sri Lankan folk religion and demonology.*
*These demons are part of living belief systems — not fiction.*

</div>
