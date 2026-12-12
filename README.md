# kristal-i18n

[![license](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue)](LICENSE-APACHE) <img src="https://img.shields.io/github/repo-size/Bli-AIk/kristal-i18n.svg"/> <img src="https://img.shields.io/github/last-commit/Bli-AIk/kristal-i18n.svg"/> <img src="https://img.shields.io/github/v/release/Bli-AIk/kristal-i18n.svg"/> <br>
<img src="https://img.shields.io/badge/Deltarune-001225?style=for-the-badge&labelColor=001225&logo=undertale&logoColor=ff0000" /> <img src="https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white" /> <img src="https://img.shields.io/badge/Kristal-FF6B35?style=for-the-badge&logo=love2d&logoColor=white" />

![In battle](./screenshot-battle.png)

<details>
<summary>More screenshots (save screen / ability / debug / light world inventory)</summary>

![Save screen](./screenshot.png)

![Ability screen](./screenshot-ability.png)

![Debug screen](./screenshot-debug.png)

![Light world inventory](./screenshot-light-inventory.png)

</details>

**kristal-i18n** — a multilingual localization library for Kristal, with English and Simplified Chinese built in.

| English | 简体中文                        |
| ------- | ------------------------------- |
| English | [简体中文](./README_zh_hans.md) |

## Kristal Version Support

| `kristal`                                                                                                                     | `kristal-i18n` |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------- |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/eeb62345937bb572561174d973d8e51f6327c869) (`eeb6234`, 2026-12-07) |                |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/eaf9e0ef4472f2a8090a76fc8b6194230c3e30f7) (`eaf9e0e`, 2026-10-18) | 0.6.1          |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/8e592d84065263138d4e92593f0a4ab780d93822) (`8e592d8`, 2026-09-21) | 0.6.0          |
| [v0.11.0-dev](https://github.com/KristalTeam/Kristal/commit/f62afea63ccab02f468c24ac0d096bd8a2c9aa81) (`f62afea`, 2026-08-16) | 0.5.0 - 0.5.3  |
| [v0.10.0](https://github.com/KristalTeam/Kristal/commit/752bc0688ba97ca8a256ba9125b7e05a1ca6edbd) (`752bc068`, 2026-06-23)    | 0.1.0 – 0.4.1  |

## Design Goals

Four features:

**1. Simple yet powerful**

There is only **one new API** to use day-to-day — `Game:loc`. Everything else is an extension of the vanilla API: write `{key}` in any text and it gets translated; in mixed text, only the braced parts are processed. No new framework to learn, no data structures to restructure — in the vast majority of cases, write it the vanilla way, localize it the same way.

**2. Comprehensive coverage**

Dialogue, cutscenes, choices, built-in items and spells, light/dark world UI, save screen, shop, debug menu, battle... every place text shows up is hooked. The bundled Simplified Chinese localization already achieves all of this, and serves as a complete reference to look at.

**3. Texture localization**

Drop resources under `lang/<language>/...` paths and they replace the vanilla assets per language — sprites, fonts, audio and video alike. Chinese buttons, icons and titles switch over seamlessly, with zero code changes.

**4. Selective name translation**

Mark character names in dialogue with `[name:xxx]` rich text and maintain them per language in `lang/names.json`.

## How to Use

Three steps, done:

**1. Install the library**

Install it as a submodule (recommended — keeps the library versioned alongside your mod):

```sh
git submodule add https://github.com/Bli-AIk/kristal-i18n.git libraries/kristal-i18n
git submodule update --init --recursive
```

Or, without Git: download the [release source](https://github.com/Bli-AIk/kristal-i18n/releases) (or clone the latest code for rolling updates) and drop the whole folder into your mod:

```text
mods/your_mod/libraries/kristal-i18n/
```

**2. Write a JSON**

Create `lang/<language>.json` in your mod and write the text you want to translate:

```json
{
  "room1.hello": "* Hello there!"
}
```

**3. Use curly braces**

Reference it with `{key}` in your code:

```lua
cutscene:text("{room1.hello}")
```

Done. Players can switch languages in the in-game **settings menu** (default `en` / `zh_hans`).

For development, pass `--lang <language>` to the launcher (for example `--lang en`
or `--lang zh-hans`) to select the startup language without changing the save file.
The name language can be selected the same way with `--name-lang <language>`.

Besides curly braces, you can also call `Game:loc` directly:

```lua
Game:loc("room1.hello")                    -- ID lookup
Game:loc("room1.hello", {name = "Kris"})   -- with variables
```

> ⚠️ **API is NOT compatible with the original LangLib**: the first argument of `Game:loc` is always an ID; LangLib's `Game:loc("fallback", "id")` form is not accepted. Missing IDs render as `<id> is missing`.

## Content Library Integration

Content libraries that receive a raw item name instead of an item object can
resolve its existing localization key without rebuilding Kristal's Registry:

```lua
local i18n = Mod.libs["kristalI18n"]
local key, item_id = i18n:getItemTextLocalizationKey(raw_name, "name", preferred_id)
local localized_name = key and Game:loc(key) or raw_name
```

The method returns `key, item_id`, or `nil` when no loaded item localization
matches. `field` is normally `"name"` or `"description"`; an item's
`use_name` is recognized as a `"name"` alias. Supply `preferred_id` when
shared source text would otherwise be ambiguous.

## More Tips

- **Names**: define per-language names in `lang/names.json`, reference them with `[name:kris]` in text
- **Tiled dialogue**: write `{key}` directly in the `text1`/`text2` properties of NPCs/Interactables
- **Choices**: `cutscene:choicer({"{choice.yes}", "{choice.no}"})`
- **Variables**: write `[var:name]` in text, pass values via `Game:loc("key", {name = "Kris"})`
- **Mixed text**: `cutscene:text("* {name_susie} threw a punch!")` — only the braced parts are translated
- **Asset overrides**: put fonts, sprites, and audio under `lang/<language>/...` paths for automatic per-language switching. Textures also support a name-language layer (`lang/<text-language>/<name-language>/...`); when the name language differs from the text language, assets in the name language's own layer (`lang/<name-language>/<name-language>/...`, e.g. the bundled Chinese party name sprites) still apply

## Configuration

Defaults live in `lib.json`; override them in your mod's `mod.json`:

```json
"config": {
    "kristalI18n": {
        "defaultLanguage": "auto",
        "languages": ["en", "zh_hans"],
        "languageNames": {
            "en": "English",
            "zh_hans": "简体中文"
        },
        "languageToggleKey": "f7",
        "cjkFixedTextSpacing": 4,
        "cjkDialogueTextSpacing": 4,
        "cjkTitleTextSpacing": 2,
        "cjkDialogueYOffset": -1,
        "cjkTypewriterSpeedMultiplier": 1
    }
}
```

- `defaultLanguage` — a specific language ID or `"auto"` (detects the system language and picks the best match); the name language is independent from the text language
- `languageToggleKey` — the key that quickly toggles the language; set to `false` to disable
- `cjk*` — fine-tuning for Chinese typesetting: fixed character spacing, dialogue spacing and vertical offset, and typewriter speed multiplier. These adjustments exist specifically for Chinese (not needed for English); override them to fit other CJK languages or tweak the look
- `cjkTitleTextSpacing` — spacing for party titles and the menu description box; defaults to half of `cjkFixedTextSpacing`

## Upstream & References

This library's hook skeleton and preset ID patterns are inherited from [LangLib](https://gamebanana.com/mods/627141) on GameBanana (API-incompatible, see the warning above), and references the following Chinese localization projects:

The bundled Chinese texture overrides use texture assets from [Goodman 3 Localization Group | UNDERTALE & DELTARUNE Chinese Localization](https://github.com/gm3dr/).

| Project                                                                                                                                          | Author/Organization                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| [LangLib](https://gamebanana.com/mods/627141)                                                                                                    | Elioze                                                                                                  |
| [DELTARUNE: Frostveil](https://www.bilibili.com/video/BV12nQKB9E3V) and [Frozen Heart](https://www.bilibili.com/video/BV18CC4Y6EFo) localization | [WasneetPotato](https://space.bilibili.com/1641628190)                                                  |
| [DeltaruneChinese](https://github.com/gm3dr/DeltaruneChinese)                                                                                    | [Goodman 3 Localization Group \| UNDERTALE & DELTARUNE Chinese Localization](https://github.com/gm3dr/) |
| Chinese fork                                                                                                                                     | AIk                                                                                                     |

## Contributing

Issues and Pull Requests are welcome.

I fully support and welcome pull requests for translations in your language! That's exactly why I created this localization library—to help everyone make games and translate existing ones in their native languages.

This library focuses on the **framework's built-in texts**. For a step-by-step guide on adding a new language, see the [English guide](CONTRIBUTING.md) or the [简体中文指南](CONTRIBUTING_zh_hans.md). To translate the vanilla template content (the demo mod), see the [kristal-i18n-example contributing guide](https://github.com/Bli-AIk/kristal-i18n-example/blob/main/CONTRIBUTING.md).

## License

Dual-licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or http://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)
