<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><br />

- [Overview](#overview)
- [Structure Elements](#structure-elements)
- [Control Elements](#control-elements)
- [Content Elements](#content-elements)
- [Choosing the Right Element](#choosing-the-right-element)
- [Common Control Fields](#common-control-fields)

</details>

## [Overview][Top]

Elements are the building blocks rendered by LibSettingsDesigner. Categories,
pages, and groups define structure. Controls edit values or run actions. Content
elements provide dashboard, notes, and help/info pages.

For all shared fields and aliases, see [Field Glossary](Field-Glossary).

## [Structure Elements][Top]

| Element | Purpose |
| :------ | :------ |
| [Category](Category) | Top-level sidebar category. |
| [Page](Page) | A settings page under a category. |
| [Group](Group) | A section of controls inside a page. |

## [Control Elements][Top]

| Element | Purpose |
| :------ | :------ |
| [Toggle](Toggle) | Boolean on/off setting. |
| [Slider](Slider) | Numeric range setting. |
| [Dropdown](Dropdown) | Single choice from a list. |
| [MultiDropdown](MultiDropdown) | Multiple choices stored as a boolean map. |
| [Input](Input) | Text, numeric, or multiline input. |
| [Button](Button) | Action row. |
| [ColorPicker](ColorPicker) | Single color value. |
| [ColorPalette](ColorPalette) | Multiple keyed colors in one row. |
| [ColorOverrides](ColorOverrides) | Legacy alias for ColorPalette. |
| [SoundDropdown](SoundDropdown) | Single sound choice with preview support. |
| [CheckboxDropdown](CheckboxDropdown) | Boolean setting plus related dropdown. |
| [ReorderList](ReorderList) | Ordered editable list. |
| [Custom](Custom) | Host-rendered controls or pages with library-owned navigation and lifecycle. |

## [Content Elements][Top]

| Element | Purpose |
| :------ | :------ |
| [InlineHint](InlineHint) | Always-visible guidance spanning control columns. |
| [Notes](Notes) | Hover notes, rich notes, text, images, and spacers. |
| [Dashboard](Dashboard) | Landing dashboard configuration. |
| [InfoPage](InfoPage) | Static/help pages with text, commands, buttons, and spacers. |
| [Expandable](Expandable) | Collapsible info-page sections for changelogs, FAQs, and release notes. |

## [Choosing the Right Element][Top]

| Need | Use |
| :--- | :-- |
| Enable/disable a feature | [Toggle](Toggle) |
| Numeric value with min/max | [Slider](Slider) |
| Pick exactly one option | [Dropdown](Dropdown) |
| Pick multiple options | [MultiDropdown](MultiDropdown) |
| Free text or number entry | [Input](Input) |
| Run an action instead of storing a setting | [Button](Button) |
| Store one color | [ColorPicker](ColorPicker) |
| Store several keyed colors | [ColorPalette](ColorPalette) |
| Pick and preview a sound | [SoundDropdown](SoundDropdown) |
| Toggle plus related mode/threshold | [CheckboxDropdown](CheckboxDropdown) |
| Let users reorder entries | [ReorderList](ReorderList) |
| Host a specialized editor | [Custom](Custom) |
| Keep guidance visible without hovering | [InlineHint](InlineHint) |
| Add long explanatory hover help | [Notes](Notes) |
| Create a non-settings help page | [InfoPage](InfoPage) |
| Add collapsible changelog text | [Expandable](Expandable) |
| Create a landing overview | [Dashboard](Dashboard) |

## [Common Control Fields][Top]

Most controls share these fields:

```lua
{
  id = "stableControlID",
  key = "directDBKey",
  type = "toggle",
  label = "Visible label",
  description = "Short row description.",
  default = true,
  groupID = "behavior",
  order = 100,
  keywords = { "alias", "old setting name" },
}
```

Use explicit `getValue`/`setValue` instead of `key` for nested DB values or
runtime refresh that cannot be handled by a simple direct assignment.

[//]: # (Links)
[Top]: #Top
