# Pull Request

## Description

Describe what this PR changes and why.

---

## Change Type

- [ ] Runtime code change
- [ ] Blueprint modification
- [ ] Editor tooling change
- [ ] Validation change
- [ ] Documentation update
- [ ] Input System change (manual step required)

---

## AI Compliance Checklist

If this PR was created or assisted by an AI agent:

- [ ] Only "_" prefixed folders were modified
- [ ] No third-party assets were modified
- [ ] No Unity-generated folders were modified
- [ ] No direct scene YAML edits were made

---

## Blueprint Checklist (if applicable)

- [ ] Blueprint schema respected
- [ ] No undocumented fields added
- [ ] Builder regenerates content deterministically
- [ ] No drift detected after regeneration

---

## Input System Checklist (if applicable)

If this PR requires changes to:

Assets/Input System/*.inputactions

Then confirm:

- [ ] Input actions were updated manually in Unity Editor
- [ ] Action names match runtime code usage
- [ ] Bindings verified in Play Mode
- [ ] No duplicate actions introduced

---

## Validation

- [ ] Project compiles
- [ ] EditMode tests pass
- [ ] Validation tools pass
- [ ] No new warnings introduced