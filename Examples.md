<a name="Top"></a>
<details open><summary><strong>Contents</strong></summary><br />

- [Examples](#examples)
- [Suggested Reading Order](#suggested-reading-order)
- [How to Use These Samples](#how-to-use-these-samples)

</details>

## [Examples][Top]

| Example | Purpose |
| :------ | :------ |
| [Minimal Addon](Minimal-Addon) | Small direct Config/UI setup. |
| [Complete Settings Center](Complete-Settings-Center) | End-to-end sample with dashboard, groups, controls, notes, search aliases, and slash command. |
| [Wrapper Bridge Pattern](Wrapper-Bridge-Pattern) | Addon wrapper helpers over the raw Config/UI APIs. |
| [Dependent Controls](Dependent-Controls) | Parent/child enablement and visibility. |
| [Dynamic Dropdowns](Dynamic-Dropdowns) | Lists built from runtime data. |
| [Nested Database Values](Nested-Database-Values) | Explicit getters/setters for nested saved-variable tables. |
| [Search and New Badges](Search-And-New-Badges) | Search aliases, renamed settings, and new-feature badges. |
| [Runtime Refresh](Runtime-Refresh) | Updating rendered rows after external state changes. |
| [Custom Hosted Editors](Custom-Hosted-Editors) | Host complex editors, record lists, and table-like pages inside the settings center. |
| [Support Links](Support-Links) | Discord, GitHub, Ko-fi, website, and support buttons on an info page. |
| [Flexible Layouts](Flexible-Layouts) | Sidebar sections, tab panels, full-width pages, group columns, and row actions. |
| [Theme Colors](Theme-Colors) | Global UI chrome color overrides with per-key fallback to defaults. |
| [Theme Borders](Theme-Borders) | Backdrop border asset overrides with per-zone fallback to defaults. |

## [Suggested Reading Order][Top]

1. [Vendoring](Vendoring)
2. [Quick Start](Quick-Start)
3. [Field Glossary](Field-Glossary)
4. [Elements](Elements)
5. [Complete Settings Center](Complete-Settings-Center)
6. [Wrapper Bridge Pattern](Wrapper-Bridge-Pattern), when the host addon has wrappers

## [How to Use These Samples][Top]

- Copy the structure, not the placeholder names.
- Replace `MyAddon`, `MyAddonDB`, and feature names with host addon names.
- Keep `assetRoot` pointed at the vendored library folder.
- Keep ids stable and non-localized.
- Prefer direct `key` fields for simple DB values.
- Prefer explicit getters/setters for nested DB values or runtime refresh.
- Add keywords for old option names or likely user search terms.
- Do not rebuild the settings frame from dropdown or MultiDropdown click callbacks.

[//]: # (Links)
[Top]: #Top
