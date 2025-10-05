# Content System Analysis

**Status**: 🔴 Not Started
**Priority**: 🟡 MEDIUM - Parallel with systems analysis
**Phase**: 5 of 5

## Overview

This directory contains analysis of Mindustry's content system - how game content (blocks, units, items, liquids, status effects, etc.) is defined, loaded, and registered. Understanding the content system is essential for:

1. Knowing what content exists (blocks, units, etc.)
2. Understanding type hierarchies and inheritance
3. Extracting stats, properties, and behavior configurations
4. Implementing content registration in Rust

## Goals

Document the content system completely:

- ✅ Content type system and base classes
- ✅ Content registration and loading
- ✅ Inheritance hierarchies
- ✅ Property and stat definitions
- ✅ Default content catalog
- ✅ Modding API and extension points
- ✅ Content serialization (IDs, networking)
- ✅ Content validation

## Why This Matters

**For Server Implementation**:
- Server must know all content types and their IDs
- Server must register content in the same order as client
- Server must understand content properties for logic
- Server must validate client references to content

**For Game Logic**:
- Content defines behavior (block logic, unit stats, etc.)
- Content properties affect calculations
- Content relationships matter (recipes, requirements, etc.)

## Content Types

Mindustry has several content categories:

### 1. Blocks
Buildings, turrets, production facilities, walls, etc.

**Key Properties**:
- Size, health, build cost
- Team ownership
- Production/consumption rates
- Recipes and output
- Special behaviors

### 2. Units
Mobile entities (ground, flying, naval).

**Key Properties**:
- Movement speed, health, armor
- Weapons and abilities
- AI behavior type
- Build/production requirements

### 3. Items
Resources transported by conveyors.

**Key Properties**:
- Color, icon
- Explosive/flammable
- Radioactivity

### 4. Liquids
Fluids transported by conduits.

**Key Properties**:
- Color, viscosity
- Temperature, flammability
- Gas/liquid state

### 5. Status Effects
Buffs/debuffs applied to units.

**Key Properties**:
- Duration
- Effect on stats
- Damage over time

### 6. Weather
Environmental effects.

### 7. Other
Planets, sectors, loadouts, etc.

## Analysis Strategy

### 1. Understand Type System

**Base Classes**:
- `Content` - Base class for all content
- `UnlockableContent` - Content that can be researched
- `Block` - Base for all blocks
- `UnitType` - Base for all units
- `Item` - Base for items
- etc.

**Inheritance Hierarchies**:
```
Content
├── UnlockableContent
│   ├── Block
│   │   ├── Floor
│   │   ├── Wall
│   │   ├── Turret
│   │   └── ...
│   ├── UnitType
│   └── Item
└── (other content types)
```

Document the full hierarchy with properties at each level.

### 2. Content Registration

**Loading Process**:
1. How is content discovered?
2. In what order is content registered?
3. How are IDs assigned?
4. How is content initialized?

**Critical**: Content IDs must match between client and server. Document the registration order.

### 3. Property Extraction

For each content type, extract:
- All properties (fields)
- Default values
- Validation rules
- Calculation formulas

### 4. Default Content Catalog

Document all default content:
- Complete list of blocks (200+)
- Complete list of units (50+)
- All items (20+)
- All liquids (10+)
- etc.

**Format**: Tables or data files with IDs, names, and key properties.

### 5. Serialization

**Network Serialization**:
- How is content referenced in packets? (by ID, by name?)
- How are content IDs synchronized?
- What if client has different content?

**Save Serialization**:
- How is content saved in world files?
- Backwards compatibility?

## Document Organization

```
content/
├── README.md (this file)
├── 01-content-system-overview.md   # Type system, registration
├── 02-content-loading.md           # Loading and initialization
├── 03-serialization.md             # IDs and network/save formats
├── types/
│   ├── blocks.md                   # Block type hierarchy
│   ├── units.md                    # Unit type hierarchy
│   ├── items.md                    # Item definitions
│   ├── liquids.md                  # Liquid definitions
│   ├── status-effects.md           # Status effect definitions
│   └── ...
├── catalog/
│   ├── README.md                   # Default content catalog
│   ├── all-blocks.md               # Complete block list with stats
│   ├── all-units.md                # Complete unit list with stats
│   ├── all-items.md                # Complete item list
│   └── ...
└── modding/
    └── extension-points.md         # How mods add content
```

## Key Analysis Questions

### Type System
- What is the base `Content` class?
- What properties does it define?
- How does inheritance work?
- What interfaces/mixins exist?

### Registration
- Where is content registered?
- What is the registration order?
- How are IDs assigned (auto-increment, explicit)?
- Can registration order change?
- How is content looked up (by ID, by name)?

### Properties
- What properties does each content type have?
- Which are required vs. optional?
- What are the default values?
- How are properties validated?

### Content Catalog
- How many blocks exist?
- How many units exist?
- What are their IDs and names?
- What are key stats for each?

### Serialization
- How are content references serialized?
- What if content IDs don't match?
- Version compatibility?

### Modding
- How do mods register content?
- Are mod content IDs dynamic?
- How does the server handle modded content?

## Key Source Locations

### Content Type Definitions
```
Mindustry/core/src/mindustry/ctype/
├── Content.java            # Base content class
├── UnlockableContent.java  # Unlockable content
├── ContentType.java        # Content type enum
└── ...
```

### Content Implementations
```
Mindustry/core/src/mindustry/
├── world/
│   ├── Block.java          # Base block class
│   └── blocks/             # Block type implementations
├── entities/
│   └── units/
│       └── UnitType.java   # Base unit type
└── type/
    ├── Item.java           # Item definition
    ├── Liquid.java         # Liquid definition
    └── ...
```

### Default Content Catalog
```
Mindustry/core/src/mindustry/content/
├── Blocks.java             # All default blocks
├── UnitTypes.java          # All default units
├── Items.java              # All default items
├── Liquids.java            # All default liquids
├── StatusEffects.java      # All status effects
└── ...
```

### Content Loading
```
Mindustry/core/src/mindustry/
└── core/
    └── ContentLoader.java  # Content registration logic
```

## Progress Tracking

| Document | Status | Validated |
|----------|--------|-----------|
| Content System Overview | 🔴 Not Started | ❌ |
| Content Loading | 🔴 Not Started | ❌ |
| Serialization | 🔴 Not Started | ❌ |
| Block Types | 🔴 Not Started | ❌ |
| Unit Types | 🔴 Not Started | ❌ |
| Item Definitions | 🔴 Not Started | ❌ |
| Liquid Definitions | 🔴 Not Started | ❌ |
| Block Catalog | 🔴 Not Started | ❌ |
| Unit Catalog | 🔴 Not Started | ❌ |
| Modding API | 🔴 Not Started | ❌ |

### Milestones

- [ ] Type system hierarchy documented
- [ ] Registration process traced
- [ ] ID assignment mechanism understood
- [ ] All content types documented
- [ ] Default content catalog extracted
- [ ] Serialization format documented
- [ ] Modding API analyzed
- [ ] Validation complete

## Analysis Approach

### Step 1: Type System
1. Read `Content.java` and base classes
2. Map inheritance hierarchies
3. Document properties at each level
4. Create class diagrams

### Step 2: Registration
1. Trace `ContentLoader` initialization
2. Document registration order
3. Understand ID assignment
4. Verify determinism

### Step 3: Catalog
1. Read `Blocks.java`, `UnitTypes.java`, etc.
2. Extract all content with IDs and properties
3. Create reference tables
4. Count totals

### Step 4: Serialization
1. Analyze how content is referenced in packets
2. Understand content ID sync
3. Check save file format
4. Document compatibility

### Step 5: Validation
1. Verify content counts
2. Check ID consistency
3. Test with packet captures

## Template Usage

Use the [system analysis template](../templates/system-analysis-template.md) for type system documents.

For catalogs, use tables:

```markdown
## All Blocks

| ID | Name | Type | Size | Health | Build Cost |
|----|------|------|------|--------|------------|
| 0  | air  | Floor | 1x1 | 0 | - |
| 1  | ... | ... | ... | ... | ... |
```

## Dependencies

**Requires**:
- Basic architecture understanding
- Some system analysis (to understand how content is used)

**Enables**:
- System implementation (need content stats for logic)
- Network protocol (need content IDs for packets)

## Validation Strategy

1. **Content Counts**: Verify total number of each content type
2. **ID Consistency**: Ensure IDs match between analysis and running server
3. **Property Accuracy**: Spot-check properties against in-game behavior
4. **Registration Order**: Verify content loads in documented order

## Next Steps

1. Read `Content.java` and understand base type
2. Map inheritance hierarchy
3. Trace `ContentLoader` to understand registration
4. Extract default content from `mindustry/content/` package
5. Create content catalog tables

## Version

- **Mindustry**: v152.2-14-g94fc6482e
- **Arc Framework**: v152.2
- **Analysis Start**: TBD
- **Last Updated**: 2025-10-06

---

**Ready to start?** Begin by analyzing the content type system and reading the default content definitions in `mindustry/content/`.
