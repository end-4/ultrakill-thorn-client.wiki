You can add other data types, but note that:

- The data type must be serializable to JSON by Newtonsoft's JSON library.
  Either it has to be supported natively by the library,
  or you have to annotate your custom data type with
  `[JsonConverter(typeof(TheJsonConverterForYourCustomDataType))]`
- Custom UI is not supported for now, but you can edit
  the module's config file (and changes will reload live)