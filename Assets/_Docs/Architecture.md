# Unity AI-Driven Architecture

## 1. Overview

This project follows a blueprint-driven, deterministic Unity architecture
designed to support AI-assisted and agent-driven development workflows.

All first-party project code and systems are placed in folders prefixed with "_"
inside the Assets directory.

Example structure:

Assets/
├── _Scripts/
│   ├── Runtime/
│   ├── Editor/
│   └── Tests/
├── _Blueprints/
├── _Docs/
├── _Tests/
├── Asset Store/
├── Input System/
└── (Unity-generated folders)

The "_" prefix indicates:
- Project-owned systems
- AI-editable content
- Deterministic architecture components

Non-prefixed folders are:
- Third-party packages
- Unity-generated content
- External dependencies

AI agents must never modify non-prefixed folders.

---

## 2. Core Layers

The system consists of five layers:

1. Runtime Code (Assets/_Scripts/Runtime/)
2. Blueprint Layer (Assets/_Blueprints/)
3. Editor Builders (Assets/_Scripts/Editor/Builders/)
4. Validation Layer (Assets/_Scripts/Editor/Validation/)
5. Agent Orchestration Layer (external to Unity)

---

## 3. Runtime Code Layer

Location:
Assets/_Scripts/Runtime/

Contains:
- Gameplay systems
- Core logic
- Data models
- Interfaces

AI agents may modify files inside:
Assets/_Scripts/

AI agents must NOT modify:
- Assets/Asset Store/
- Assets/Input System/
- Unity-generated folders
- External packages

---

## 4. Blueprint Layer

Location:
Assets/_Blueprints/

Contains:
- LevelBlueprint definitions
- AnimatorBlueprint definitions
- AssetCatalog

Blueprints are:
- Human-readable
- AI-editable
- Deterministic
- Version-controlled

Blueprints are the authoritative source for generated content.

---

## 5. Editor Builder Layer

Location:
Assets/_Scripts/Editor/Builders/

Builders convert blueprints into Unity-generated assets.

Rules:
- Deterministic output
- No hidden state
- No reliance on manual scene editing
- No direct YAML scene editing

Builders may generate:
- Scenes
- AnimatorControllers
- Prefabs

Builders must never modify:
- Third-party asset folders
- External package content

---

## 6. Validation Layer

Location:
Assets/_Scripts/Editor/Validation/
Assets/_Scripts/Tests/
Assets/_Tests/ (if used separately)

Validation ensures quality gates before merging changes.

Validation includes:
- Missing reference checks
- Scene load verification
- Spawn point validation
- NavMesh accessibility
- Performance thresholds

All validation must pass in CI.

---

## 7. Agent Rules

AI agents are restricted to modifying:

- Assets/_Scripts/
- Assets/_Blueprints/
- Assets/_Docs/
- Assets/_Tests/

Agents must never modify:

- Assets/Asset Store/
- Assets/Input System/
- Unity-generated folders
- ProjectSettings (unless explicitly instructed)

---

## 8. Determinism Policy

The project enforces:

- Text-based source of truth
- Reproducible content generation
- No manual scene editing without blueprint update
- No direct YAML editing

If drift occurs between generated content and blueprints,
CI must detect it.

---

## 9. CI Pipeline

CI Steps:

1. Restore Unity project
2. Run EditMode tests
3. Run validation tools
4. Optionally regenerate content and detect drift

Only "_" prefixed folders may be modified by AI.

---

## 10. Public-to-Private Compatibility

This architecture supports:

- Public repository with placeholder assets
- Private asset packs
- Cloud AI agents
- Future migration to local LLM

Folder prefixing ensures safe AI boundaries.

---

## 11. Long-Term Goals

- Multi-agent orchestration
- Scalable AI-driven content generation
- Local LLM support
- Deterministic blueprint-driven workflows
- Professional CI enforcement