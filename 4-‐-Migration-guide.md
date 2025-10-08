# 🧭 Icon Library Migration Guide
**From:** `Grommet Icons (Legacy)`  
**To:** `HPE Design System Icons`

---

## Overview
This migration introduces an updated icon library with improved naming consistency, clearer semantics, and refined visual alignment.  
Some icons remain unchanged, others are deprecated, and several have been remapped to new names for consistency.

---

## 1. Migration Summary

| Category | Description | Action Required |
|---------------|--------------|-----------------|
| ✅ **No change** | Icon name and purpose are identical between libraries. | Repoint library — existing imports will continue to work. |
| ⚠️ **Deprecated** | Icon is removed with no direct replacement. | Review each use; replace with a suitable semantic or visual alternative where appropriate. Request help from the DS team if no candidate is found. |
| 🔁 **Remapped** | Icon name or glyph meaning has changed. | Update import paths and component references according to the mapping table provided. |
| 🌟 **New** | Icon is a new addtion to the set. | No migration steps required. |
---

## 2. How to Migrate in Code

If your project imports icons as React components (for example, from a shared package), update your imports to match the new library.

**Library example:**

    // Before
    import { Alert } from 'grommet-icons';

    // After
    import { Alert } from 'HPE-icons';


**Renamed Example:**

    // Before
    import { StatusCriticalSmall  } from 'grommet-icons';

    // After
    import { StatusCritical } from 'HPE-icons';

### Tips
- Deprecated icons will no longer resolve — remove or replace before upgrading.
- Run a build or TypeScript check to catch unresolved imports.
- If you use automated visual regression (e.g., Storybook with Chromatic or Loki), trigger a full re-snapshot after migration.
- For design QA, verify all icon components still match their intended semantic meaning and scale (typically 24 px).

---

## 3. Mapping Reference

| Legacy Name | New Name | Status | Notes |
|--------------|-----------|--------|-------|
| `FormCheckmark ` | `Checkmark` | 🔁 Remapped | Removed scaled set |
| `LineChart` | `ChartLine` | 🔁 Remapped | Naming convention re-ordered to help grouping & discoverability  |
| `CaretRightFill` | `CaretRight` | 🔁 Remapped | Removed fill set to standardize usage |
| `Facebook` | - | ⚠️ Deprecated | Removed — not a glyph icon |
| `Grommet` | - | ⚠️ Deprecated | Removed — not a glyph icon |
| - | `CloudComputer` | 🌟 New | Added to existing set|
| - | `AiGen` | 🌟 New | Created for new usecase |
| `User` | `User` | ✅ Unchanged | — |
| `Bluetooth` | `Bluetooth` | ✅ Unchanged | — |

*(Full mapping available in the accompanying CSV.)*

---

## 4. Review Checklist

- [ ] Confirm all deprecated icons have been removed or replaced.  
- [ ] Verify new icon names align with design tokens or semantic categories.  
- [ ] Check build logs for any unresolved imports.  
- [ ] Review icon visuals in UI to ensure consistency with system scale and color inheritance.

---

## 5. Communication Notes

- **Developers:** Use only icons from `HPE icons library` going forward.   
- **Designers:** Ensure handoff and documentation reference only new icon names and visual examples.
