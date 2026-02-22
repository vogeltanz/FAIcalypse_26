# Blueprint System Specification

## 1. Location and Ownership

All blueprints reside in:

Assets/_Blueprints/

No blueprint files may exist outside this directory.

Blueprints are AI-editable and version-controlled.

---

## 2. Philosophy

Blueprints are the single source of truth for generated content.

Unity scenes and animator controllers must be reproducible
from blueprint definitions.

Blueprints must be:
- Human-readable
- Deterministic
- Explicit
- Version-controlled

---

## 3. Level Blueprint

Location:
Assets/_Blueprints/Levels/

Example:

{
  "schemaVersion": 1,
  "levelId": "level_01",
  "seed": 12345,
  "parameters": {
    "difficulty": 1,
    "targetLength": 120
  },
  "objects": [
    {
      "assetId": "env_wall_straight",
      "position": [0, 0, 0],
      "rotation": [0, 0, 0],
      "scale": [1, 1, 1]
    }
  ]
}

Rules:

- assetId must exist in AssetCatalog
- All transforms must be explicit
- Builder must not guess missing values
- No direct scene file modification allowed

---

## 4. Animator Blueprint

Location:
Assets/_Blueprints/Animators/

Example:

{
  "schemaVersion": 1,
  "controllerId": "player_loc",
  "parameters": [
    { "name": "Speed", "type": "Float" }
  ],
  "states": [
    { "name": "Idle", "motion": "anim_idle" }
  ],
  "transitions": []
}

Rules:

- All referenced motions must exist
- All parameters must be declared
- No implicit transitions
- Deterministic rebuild required

---

## 5. Asset Catalog

Location:
Assets/_Blueprints/Assets/catalog.json

Example:

{
  "schemaVersion": 1,
  "assets": [
    {
      "id": "env_wall_straight",
      "path": "Assets/Asset Store/EnvironmentPack/WallStraight.prefab",
      "category": "environment",
      "tags": ["wall", "structural"],
      "footprint": [4, 3, 0.5]
    }
  ]
}

Rules:

- id must be unique
- path must be valid Unity asset path
- Catalog may reference third-party folders
- AI agents must never modify third-party asset files

---

## 6. Folder Safety Rules

AI agents may modify:

- Assets/_Blueprints/
- Assets/_Scripts/
- Assets/_Docs/
- Assets/_Tests/

AI agents must NOT modify:

- Assets/Asset Store/
- Assets/Input System/
- Unity-generated folders
- External packages

---

## 7. Drift Detection

If:

- Generated scene differs from blueprint
- Animator differs from blueprint

CI must fail.

Blueprint is authoritative.

---

## 8. Schema Versioning

All blueprints must include:

"schemaVersion": 1

Schema updates must:
- Increment version
- Include migration logic
- Preserve backward compatibility where possible

---

## 9. Future Blueprint Types

Planned:

- EncounterBlueprint
- NPCBehaviorBlueprint
- LootTableBlueprint
- AudioZoneBlueprint

All must reside under Assets/_Blueprints/
and follow deterministic principles.