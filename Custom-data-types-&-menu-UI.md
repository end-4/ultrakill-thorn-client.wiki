> [!NOTE]
> When copying code from this page, remember to fill in the placeholder names that are in UNDERSCORE_SEPARATED_CAPS

# Adding a data type and/or UI for a data type

## 1. The data type itself

It doesn't have to be anything special (as in there's no strictly required interface), 
but if you're implementing one, to make sure it works well with the current system, 
you should implement `IEquatable<YOUR_DATA_TYPE>`, for recognizing default values.
In Rider, functions for this interface can be automatically generated (idk about Visual Studio)


The main example is Thorn's [`Keybind`](https://github.com/end-4/ultrakill-thorn-client/blob/main/ThornClient/Core/DataTypes/Keybind.cs).
It includes a key and a modifier, and equality is the equality of both values. (you can ignore the ToString methods)

## 2. Making sure a data type works

It must be serializable to JSON by Newtonsoft's JSON library by specifying a `JsonConverter`
(for the steps below remember to write `using Newtonsoft.Json;`)

- Write a `JsonConverter<YOUR_DATA_TYPE>` (subclass it and implement `WriteJson`/`ReadJson`). 
  Example: Thorn's [`KeybindJsonConverter`](https://github.com/end-4/ultrakill-thorn-client/blob/main/ThornClient/Core/DataTypes/KeybindJsonConverter.cs)
- Then it depends:
  - **For data types that you own**, add this attribute from the `Newtonsoft.Json` namespace on your data type. 
    Example: Thorn's [`Keybind`](https://github.com/end-4/ultrakill-thorn-client/blob/main/ThornClient/Core/DataTypes/Keybind.cs)
    ```csharp
    [JsonConverter(typeof(YOUR_JSON_CONVERTER_CLASS))]
    ```
  - **For data types that you don't own** (Unity's `Vector3` for example), you can manually register a `JsonConverter` globally.
    **However**, doing this in your own mod is discouraged, as there may be conflicts.
    We highly recommend contributing common converters to Thorn instead. But if you're adding one anyway, here's how:
    ```csharp
    using ThornClient.Managers;
    // ...
    ConfigManager.RegisterJsonConverter(new YOUR_JSON_CONVERTER_CLASS());
    ```

## 3. Adding custom UI to a data type

Technically, not having UI is acceptable by Thorn's system, as it will simply not display any UI, 
and loads saved values from the config file (with hot reload, even). But your average player probably won't care...

The process is fairly similar to adding a JSON converter:

- Write a class that implements `IConfigurableUICreator<Setting<TARGET_DATA_TYPE>>` (inherit and implement `CreateUI` that returns a GameObject).
  Example: Thorn's [KeybindUICreator](https://github.com/end-4/ultrakill-thorn-client/blob/main/ThornClient/Core/DataTypes/KeybindUICreator.cs)
    - Did I mention it's an UI creator for `Setting<TARGET_DATA_TYPE>` and not `TARGET_DATA_TYPE`? Because it's like that

- Then it again depends on whether you own the data type:
  - **You own the data type**: Specify this attribute on the data type.
    Example: Thorn's [`Keybind`](https://github.com/end-4/ultrakill-thorn-client/blob/main/ThornClient/Core/DataTypes/Keybind.cs)
    ```csharp
    [ConfigurableUICreator(typeof(YOUR_UI_CREATOR_CLASS))]
    ```
  - **You don't own the data type**: Again discouraged, but you can register it globally:
    ```csharp
    using ThornClient.Managers;
    // ...
    UICreatorManager.RegisterUICreator(typeof(Setting<TARGET_DATA_TYPE>), new YOUR_UI_CREATOR_CLASS());
    ```

# Adding only custom UI

This is fairly similar to adding custom UI for settings, but now you have a "Configurable element" instead of a data type for a `Setting`

## 1. Making a "Configurable element"

This is only an item that can be registered in a Module, not UI yet. Subclass the IConfigurable interface as follows,
then implement the required functions as suggested by your IDE.
Example: Thorn's [ConfigHeader](https://github.com/end-4/ultrakill-thorn-client/blob/main/ThornClient/Core/ConfigurableElements/ConfigHeader.cs)

```csharp
public class CUSTOM_MENU_ITEM : IConfigurableElement {
  // Implement GUID, Name, Description...
}
```

## 2. Assigning custom UI

Implement a UI creator corresponding to your menu item. Example: Thorn's [ConfigHeaderUICreator](https://github.com/end-4/ultrakill-thorn-client/blob/main/ThornClient/Core/ConfigurableElements/ConfigHeaderUICreator.cs)

```csharp
public class CUSTOM_MENU_ITEM_UI_CREATOR : IConfigurableUICreator<CUSTOM_MENU_ITEM> {
  // Implement CreateUI that returns a GameObject...
}
```

Then specify it via this attribute on top of the menu item:

```csharp
[ConfigurableUICreator(typeof(CUSTOM_MENU_ITEM_UI_CREATOR))]
```

## 3. Using the custom UI element in your Module

In the constructor, instantiate and register where you want it to be (as usual with settings and other built-in UI elements) as follows:

```csharp
var customUIElement = CUSTOM_MENU_ITEM(/*arguments...*/);
RegisterElement(customUIElement); // Optionally specify `parent: someSettingGroup` if this is in a group
```

# Thorn's built-in data types

## `Keybind`

- Contains a `Key` and a `Modifier`, both are `KeyCodes`
- The former is mandatory. If you wish to have it default to nothing, specify `KeyCode.None`. The latter is optional.
- Construction example for `Ctrl`+`A`:
  ```csharp
  var bind = new Keybind(KeyCode.A, KeyCode.LeftCtrl);
  ```
- Subscribing to bind presses:
  ```csharp
  var bindSetting = CreateSetting("settingId", "Select all", $"Keybind to switch to select all items", bind);
  bindSetting.OnPress += SomeAction;

  // Somewhere accessible
  private void SomeAction() {
    // Do stuff here
  }
  ```

## `EnemyList`

- It's a set of `EnemyType`s. Good for filtering out which enemies get special treatment, for example always have a
  tracer toward Mindflayers...
- Construction example:
  ```csharp
  new EnemyList([EnemyType.Filth, EnemyType.Gabriel])
  ```

## `EnhancedColor`

- Construction example: 
```csharp
var ecolor = new EnhancedColor(R_VALUE, G_VALUE, B_VALUE); // Just like Color
var ecolor1 = new EnhancedColor(Color.green); // You can use an existing Color too
var ecolor2 = new EnhancedColor(Color.green, mode: EnhancedColorMode.HuePulse); // This gives a hue pulse
```
- Get a regular Color: `ecolor.GetCurrentColor()`
- Usage in a setting and subscribing to changes:
```csharp
Setting<EnhancedColor> myColor = CreateSetting("myColor", "Example color", "Enhanced color description", new EnhancedColor(1f, 0.9f, 0.3f, mode: EnhancedColorMode.HuePulse));
myColor.OnChanged += UpdateDisplayColor; // This is standard for normal settings
myColor.OnEffectiveValueChanged += UpdateDisplayColor; // This is necessary for hue pulse changes

void UpdateDisplayColor() {
    // do stuff
}
```

## `FilePath` and `FolderPath`

- Basically a string wrapped in an object and offers a file/folder picker in the UI
- Both are the same in code usage, but the file picker for the former restricts to file paths and for the latter folder paths.
  This is more foolproof than letting users type a path manually, but you should still perform checks,
  because for example the chosen folder might be deleted externally
- Construction: `var myFilePath = new FilePath("/path/to/file")`, same for `FolderPath`
- Usage: For a string access the `Path` property, e.g. `myFilePath.Path`

