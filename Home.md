# Intro

Thorn is meant to be a collection of (small) utilities and HUD indicators. To support this, it includes a configuration system built from the ground up with a compact UI to scale with a huge number of (micro-)modules, and a flexible widget system. This page will help you decide whether Thorn is for you as a developer.

Wanna start right away?  [Modules/Config](https://github.com/end-4/ultrakill-thorn-client/wiki/Modules)  |  [HUD modules](https://github.com/end-4/ultrakill-thorn-client/wiki/HUD-Modules)

## Config system

- Cool things:
  - It features a compact hack-client-like UI that makes tuning settings fast and observable live
  - Powerful config values: 
    - `Keybind`s allow modifiers (like Ctrl+C) and can be subscribed easily with `+= YourMethod`
    - `EnhancedColor` supports rainbow pulse

- Downsides:
  - Its package has many dependencies. However, you as a developer should understand modularity is a good thing.
  - Thorn is quite new, so you could say it's not as mature/time-tested as PluginConfig or Configgy.

- A non-exhaustive comparison between Thorn and the other two config systems. Please remember that checkmark count is not a good scoring metric in this kind of comparison table...

| Feature                         | Thorn     | PluginConfigurator                | Configgy                |
| ------------------------------- | --------- | --------------------------------- | ----------------------- |
| Open source license             | **LGPL3** | **MIT**                           | No license              |
| Config format                   | JSON      | Newline-separated key-value pairs | **BepInEx (TOML-like)** |
| (Disk) Hot reload               | ✅        | ❌                                | ❌                      |
| UI accessible with a keybind    | ✅        | 〰️                                | ✅                      |
| Custom UI for config entries    | ✅        | ✅                                | ❌                      |
| Purely a config system          | 〰️        | ✅                                | ✅                      |
| Supports presets                | ❌        | ✅                                | ❌                      |
| Documentation                   | ✅        | ✅                                | ❌                      |

- _\* Bold indicates superior text item. BepInEx config has the bonus of being editable through mod managers like r2modman._
- _\** PluginConfigurator has a keybind to open the UI, but it's not yet released_
- _\*** The Thorn\_Core package no longer offers modules on its own, but still has more things than a traditional config mod, as it's a utility client system..._

Is Thorn for you? Start here: [Modules](https://github.com/end-4/ultrakill-thorn-client/wiki/Modules)

## HUD system

Currently, Thorn is the only HUD system library for ULTRAKILL that's working and released under an open license. If you're looking to create HUD elements that are freely draggable and can be anchored to the sides, try it!

[HUD Modules](https://github.com/end-4/ultrakill-thorn-client/wiki/HUD-Modules)

# Need help?

Come talk to `@end_4` (or just ask around) in the [ULTRAKILL Modding](https://discord.gg/fWkjujW8qY) Discord server
