<p align="center">
  <img src=".github/images/decklink-logo.png" alt="DeckLink Plugin Template" width="140" />
</p>

<h1 align="center">DeckLink Plugin Template</h1>

<p align="center">
  <strong>Official starter template for building out-of-process plugins for <a href="https://github.com/Yeek-Ltd/DeckLink">DeckLink</a>.</strong><br />
  Maintained by <a href="https://github.com/Yeek-Ltd">Yeek Ltd</a>.
</p>

---

A clean starting point for an out-of-process DeckLink (Macro Deck 3 SDK-compatible) plugin: one integration, a localized example action, `manifest.json`, `macrodeck-build.json`, and unit tests wired up out of the box.

Looking for worked examples of every capability (variables, music player, REST API config flows, virtual profiles)? See [**Yeek-Ltd/DeckLink-Sample-Plugins**](https://github.com/Yeek-Ltd/DeckLink-Sample-Plugins).

## Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [DeckLink Desktop](https://github.com/Yeek-Ltd/DeckLink) for interactive debugging

## Quick Start

```bash
git clone https://github.com/Yeek-Ltd/DeckLink-Plugin-Template.git MyPlugin
cd MyPlugin
dotnet build
dotnet test
```

Update `id`, `name`, `version`, `publisher`, and `description` in `src/MacroDeck.PluginTemplate/manifest.json`, replace `Assets/icon.svg`, and publish to [**Yeek-Ltd/DeckLink-Store-Registry**](https://github.com/Yeek-Ltd/DeckLink-Store-Registry).

## License

MIT License (see [LICENSE](LICENSE)). Based on the open-source Macro Deck Plugin Template.
