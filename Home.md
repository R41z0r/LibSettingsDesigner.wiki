<a name="Top"></a>

Welcome to the wiki for **LibSettingsDesigner**, a vendored settings-center
library for World of Warcraft addons.

LibSettingsDesigner is not a shared LibStub package. It is loaded into the host
addon's namespace as:

```lua
addon.LibSettingsDesigner.Config
addon.LibSettingsDesigner.UI
```

Use this wiki when integrating the library, adding settings pages, building
wrapper bridges, documenting elements, or validating changes.

## [Start Here][Top]

| Page | Use it for |
| :--- | :--------- |
| [Architecture](Architecture) | Mental model, data flow, runtime boundaries. |
| [Vendoring](Vendoring) | Folder layout, TOC/XML loading, assets, LibStub rules. |
| [Quick Start](Quick-Start) | Smallest useful copy/paste setup. |
| [Field Glossary](Field-Glossary) | Field names, aliases, value/default/visibility rules. |
| [Troubleshooting](Troubleshooting) | Common failures and fixes. |
| [Validation](Validation) | Checks and handoff template. |

## [Reference][Top]

| Page | Use it for |
| :--- | :--------- |
| [Config API](Config-API) | App/category/page/group/control registration and value model. |
| [UI API](UI-API) | Opening, toggling, frame state, refresh rules. |
| [Elements](Elements) | All rendered element types. |
| [Examples](Examples) | Copyable patterns and samples. |

## [Element Pages][Top]

- [Category](Category)
- [Page](Page)
- [Group](Group)
- [InlineHint](InlineHint)
- [Toggle](Toggle)
- [Slider](Slider)
- [Dropdown](Dropdown)
- [MultiDropdown](MultiDropdown)
- [Input](Input)
- [Button](Button)
- [ColorPicker](ColorPicker)
- [ColorPalette](ColorPalette)
- [ColorOverrides](ColorOverrides)
- [SoundDropdown](SoundDropdown)
- [CheckboxDropdown](CheckboxDropdown)
- [ReorderList](ReorderList)
- [Custom](Custom)
- [Notes](Notes)
- [Dashboard](Dashboard)
- [Expandable](Expandable)
- [InfoPage](InfoPage)

## [Examples][Top]

- [Minimal Addon](Minimal-Addon)
- [Complete Settings Center](Complete-Settings-Center)
- [Wrapper Bridge Pattern](Wrapper-Bridge-Pattern)
- [Dependent Controls](Dependent-Controls)
- [Dynamic Dropdowns](Dynamic-Dropdowns)
- [Nested Database Values](Nested-Database-Values)
- [Search and New Badges](Search-And-New-Badges)
- [Runtime Refresh](Runtime-Refresh)
- [Custom Hosted Editors](Custom-Hosted-Editors)
- [Support Links](Support-Links)
- [Flexible Layouts](Flexible-Layouts)
- [Theme Colors](Theme-Colors)
- [Theme Borders](Theme-Borders)

## [Principles][Top]

- Every addon owns its vendored copy.
- Feature strings belong to the host addon locale files.
- Stable ids are required for pages, groups, and controls.
- Use explicit getters/setters for anything that is not a simple profile DB key.
- Keep callbacks focused on persistence and runtime refresh.
- Use notes/info pages for long explanations instead of oversized row text.
- Do not rebuild the settings frame from dropdown or MultiDropdown selection callbacks.
- Keep documentation and examples in sync with code when source files are available.

[//]: # (Links)
[Top]: #Top
