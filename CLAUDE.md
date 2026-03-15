# CLAUDE.md — Myths-Dungeon

This file provides guidance for AI assistants working with this codebase.

## Project Overview

**Myths-Dungeon** is a mobile roguelike game built in Unity 2021.3.21f1 (LTS). Players control a party of adventurers who fight progressively harder bosses, looting items and acquiring skills between encounters to build synergistic party compositions.

**Target Platform:** Mobile (iOS/Android)
**Engine:** Unity 2021.3.21f1
**Language:** C# (.NET Standard 2.1)

---

## Repository Structure

```
Myths-Dungeon/
├── Assets/
│   ├── Scripts/           # 117 C# source files — all game logic
│   ├── Scenes/            # 9 Unity scenes (Menu, Run, Hub, Fight, Loot, Skill, Tavern, …)
│   ├── Resources/         # ScriptableObject data, prefabs, models, animations, tilesets
│   │   ├── Data/          # Game data definitions (heroes, bosses, skills, items)
│   │   ├── Prefabs/       # Runtime-spawned prefabs
│   │   ├── Models/        # 3D/2D art assets
│   │   └── Animations/    # Animation clips
│   ├── Plugins/           # Third-party: DOTween, Android support
│   └── TextMesh Pro/      # UI text rendering assets
├── Packages/
│   ├── manifest.json      # Unity package dependencies
│   └── packages-lock.json # Locked dependency versions
└── ProjectSettings/       # Unity project configuration
```

### Scripts Directory

```
Assets/Scripts/
├── Entities/              # Core entity classes
│   ├── Entity.cs          # Base class: health, armor, shields, damage/heal
│   ├── Hero.cs            # Player-controlled heroes: abilities, cooldowns, threat
│   ├── Enemy.cs           # Boss enemies: level-scaled stats, spell casting
│   └── Definitions/       # ScriptableObject data for heroes and enemies
├── CombatComponents/      # Composable combat mechanics
│   ├── TriggerManager.cs  # Global event bus for passive triggers
│   ├── Passives/          # Passive effect runtime instances
│   ├── Effects/           # Effect implementations (damage, heal, shield, …)
│   ├── Conditions/        # Boolean condition checks
│   ├── DynamicValues/     # Composable value computation
│   ├── Abilities/         # Ability definitions and targeting
│   ├── Skills/            # Skill definitions (deck-building)
│   └── Projectile/        # Projectile spawning and movement
├── Managers/              # Singleton orchestrators
│   ├── GameManager.cs     # Scene loading
│   ├── RunManager.cs      # Run state, hero roster, boss progression
│   ├── FightManager.cs    # Combat encounter, threat system
│   └── Activities/        # Per-scene managers (LootManager, SkillLootManager, TavernManager)
├── Controls/              # Input handling, tooltips
├── Visuals/               # Visual feedback utilities
└── Misc/                  # Shared enums and data structs
    ├── Carac.cs           # Character attribute enum
    ├── Rarity.cs          # Item/skill rarity
    └── SkillTag.cs        # Hero class tags for skill filtering
```

---

## Architecture

### Core Design Pattern: Data-Driven Composition

All game mechanics are defined as **ScriptableObjects** (in `Resources/Data/`) and composed at runtime. This separates *data* (what a skill does) from *execution* (how it runs).

Key composable types:
- **AbilityDefinition** — effects, cooldown, targeting mode
- **PassiveDefinition** — trigger, conditions, effects, cooldown
- **SkillDefinition** — subclasses: `PassiveSkillDefinition`, `CooldownModificationSkillDefinition`, `AddAbilityEffectsSkillDefinition`
- **Effects** — `DealDamageEffect`, `HealEffect`, `ShieldEffect`, `PlacePassiveEffect`, etc.
- **Conditions** — `AbilityCastCondition`, `IsCriticalCondition`, `PassiveCountCondition`, etc.
- **DynamicValues** — `ConstantDynamicValue`, `CaracDynamicValue`, `PercentHpValue`, `AddDynamicValue`, etc.

### Singleton Managers

All managers use Unity's singleton pattern (accessible via `Instance`):

| Manager | Responsibility |
|---|---|
| `GameManager` | Scene loading orchestration |
| `RunManager` | Run state, hero roster, boss list, run progression |
| `FightManager` | Active combat, threat tracking, turn flow |
| `TriggerManager` | Global event bus (passive/ability triggers) |
| `PassivePool` | Object pool for passive instances |
| `ProjectileManager` | Projectile spawning and pooling |

### Trigger / Event System

`TriggerManager` maps `Trigger` enum values to `UnityEvent<Context>` listeners. Passives register on specific triggers and fire their effects when those triggers fire.

```csharp
// Trigger types (Trigger enum)
OnPull, OnUseAbility, OnHeal, OnDamageReceived, OnCrit, EveryTick, …

// Context struct carries: caster, target, value, ability, isCrit, etc.
TriggerManager.Instance.FireTrigger(Trigger.OnCrit, context);
```

### Entity Hierarchy

```
Entity            ← base: HP, armor, shields, damage/heal
├── Hero          ← abilities, cooldowns, threat, drag input
└── Enemy         ← level-scaled stats, spell casting
```

---

## Key Game Systems

### Damage Formula

```csharp
// Entity.cs
if (armor >= 0)
    damage = baseDamage * (100f / (100f + armor));
else
    damage = baseDamage * ((100f - armor) / 100f);

// Critical hits
if (isCrit)
    damage *= (100f + critPower) / 100f;
```

### Shield System

- Entities can hold multiple shield layers simultaneously
- Each shield has an optional duration; expired shields are removed
- Shields absorb damage before health is reduced
- Total shield is capped at entity's max HP

### Threat / Aggro System

- Heroes accumulate threat through damage dealt and healing done
- Tank heroes apply a **5× threat multiplier**; others use 1×
- The enemy targets the hero with the highest current threat
- Implemented in `FightManager.cs`

### Stat System

Stats use the `Carac` enum: `MaxHp`, `CurrentHp`, `Armor`, `Power`, `CritChance`, `CritPower`, `Mastery`, `AbilityHaste`.

- **Flat bonuses** (Armor, CritChance, CritPower): added directly
- **Percentage bonuses** (Power, MaxHp): multiplicative — `+20% Power` → `basePower × 1.2`
- Items and skills can grant **personal** (per-hero) or **global** (all heroes) stat bonuses

### Passive Trigger Frequency

```csharp
// PassiveDefinition fields
int triggerCount;       // how many triggers required before firing
int endTriggerCount;    // trigger count after which passive expires
float internalCooldown; // minimum seconds between activations
```

### Roguelike Progression

1. **Fight** — defeat boss
2. **Loot** — choose items from pool (`LootManager`)
3. **Skill Loot** — choose skills for heroes (`SkillLootManager`)
4. **Tavern** (optional) — hub between runs (`TavernManager`)
5. State persists across scenes via `RunManager`

---

## Code Conventions

### Naming

| Element | Convention | Example |
|---|---|---|
| Classes | PascalCase | `HeroDefinition`, `DealDamageEffect` |
| Public fields/properties | PascalCase | `MaxHp`, `AbilityDefinition` |
| Private fields | `_camelCase` | `_isDragging`, `_currentCooldown` |
| Local variables | camelCase | `targetHero`, `damageAmount` |
| Enums | PascalCase (type and values) | `Carac.Power`, `Rarity.Rare` |
| ScriptableObject assets | Title Case | `"Fireball Ability"`, `"Warrior Passive"` |

### Patterns to Follow

- **New effects**: Create a class in `Assets/Scripts/CombatComponents/Effects/` extending the base `Effect` class.
- **New conditions**: Create a class in `CombatComponents/Conditions/` extending `Condition`.
- **New dynamic values**: Extend `DynamicValue` in `CombatComponents/DynamicValues/`.
- **New skills**: Create a `SkillDefinition` subclass or reuse existing ones; wire via ScriptableObject.
- **New heroes**: Create `HeroDefinition` ScriptableObject in `Resources/Data/Heroes/<Role>/`.
- **New bosses**: Create `EnemyDefinition` in `Resources/Data/Bosses/`.
- Use `#region` / `#endregion` to group logical sections within longer files.
- Managers are singletons; access via `<ManagerName>.Instance`.

### What to Avoid

- Do not bypass the trigger system for passive effects — always route through `TriggerManager`.
- Do not store run-persistent state outside `RunManager`.
- Do not hardcode stat values — use `DynamicValue` ScriptableObjects and the `Carac` enum.
- Do not add MonoBehaviours to purely data classes; keep definitions as ScriptableObjects.

---

## Scenes

| Scene | Purpose |
|---|---|
| `MenuScene` | Main menu, game entry |
| `RunScene` | Run overview, hero roster display |
| `FightScene` | Active combat encounter |
| `LootScene` | Item selection after boss kill |
| `SkillScene` | Skill acquisition (deck-building) |
| `TavernScene` | Hub / between-run activities |
| `ContinueScene` | Continue a saved run |

Scenes are loaded additively via `GameManager`.

---

## Dependencies

| Package | Purpose |
|---|---|
| `com.unity.2d.sprite` / `.tilemap` / `.animation` | 2D rendering |
| `com.unity.textmeshpro` | UI text |
| `com.unity.inputsystem` | Input handling |
| `com.unity.purchasing` | In-app purchases |
| `com.unity.timeline` | Cutscene/animation timelines |
| `com.unity.test-framework` | Unit testing (framework present, no tests yet) |
| DOTween (Demigiant) | Tween animations and visual feedback |

---

## Testing

The project includes `com.unity.test-framework` but **no tests are currently implemented**. When adding tests:
- Place EditMode tests in `Assets/Tests/EditMode/`
- Place PlayMode tests in `Assets/Tests/PlayMode/`
- Run via Unity Test Runner (Window → General → Test Runner)

---

## Asset Naming Conventions

- **ScriptableObject data files**: Located in `Resources/Data/`, named descriptively (e.g., `"Terrestran"`, `"Holy Strike Ability"`)
- **Prefabs**: Located in `Resources/Prefabs/`, PascalCase (e.g., `Hero.prefab`, `DamageBubble.prefab`)
- **Models**: Organized by entity type under `Resources/Models/Heroes/<Class>/` or `Resources/Models/Bosses/`
- **Skills**: Organized by rarity and class under `Resources/Data/Skills/Common|Uncommon|Rare/`
- **Items**: Organized by rarity under `Resources/Data/Items/Common|Rare|Epic|Legendary/`
