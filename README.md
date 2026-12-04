# Quick Preset

A small, light menu for SillyTavern **Chat Completion** presets.

## Features
- Switch presets
- Turn prompt toggles on and off, with search
- Create your own toggles, and view, edit or delete them (✎)
- Star toggles to keep them at the top (remembered per preset)
- **Profiles:** save several setups of toggles and quick settings for one preset (for example Smut and Angst)
  and switch in one tap
- Bulk import custom toggles from one preset into another

## Installation
Upload `manifest.json`, `index.js`, `presets.js`, `profiles.js` and `style.css` to the top level of a GitHub repository,
then use **Extensions → Install extension** with its URL.

## Usage
**New or edit:** tap **+ New toggle** or ✎, fill it in, **Apply**, then **Save preset**. New toggles start off.
Tap the sliders icon near the chat input.

- Toggle changes apply right away. Press **Save preset** to keep them in the preset.
- **Import:** pick From and To, tick the toggles, then Import. If To is the current preset, press
  **Save preset** afterwards. Any other preset is saved immediately.

## Profiles
Set your toggles and settings, open **Profiles**, then **+ Save current as profile**. Tap a name to apply it.
**Update** overwrites it with what you have now. Profiles are stored by the extension, so you don't need to
save the preset for them. Renaming a preset leaves its profiles under the old name.

## Notes
- Importing cannot be undone. Export a copy of the target preset first.
- Imported toggles are added at the end of the list, so reorder them in SillyTavern if position matters.
- Built-in prompts (Main, Jailbreak, character info and so on) are not imported.
- Regex scripts, samplers and other preset settings are not copied.
  
