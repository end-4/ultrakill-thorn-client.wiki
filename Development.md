## Contributing guidelines

See [`CONTRIBUTING.md`](https://github.com/end-4/ultrakill-thorn-client/blob/main/CONTRIBUTING.md)

## Architecture

Mostly "managers and managed items" or whatever you call it. Notable managers/systems:

- `ModuleManager`: Discovers `Module`s on startup and instantiate them
- `UICreatorManager`: Stores UI creators for `Setting`s & other UI elements
- `ConfigManager`: Handles saving, loading, and serialization of Module `Setting`s
- `ProfileManager`: Handles switching profiles. Used by `ConfigManager`.
- Other stuff are mostly shit I don't wanna copy paste everywhere

Of course I won't explain everything in one written text. There's [DeepWiki](https://deepwiki.com/end-4/ultrakill-thorn-client) (I hope it does generate properly) for AI-generated documentation. You can ask it questions too, which could be pretty useful.