# Welcome to the SerializedConfiguration wiki!
SerializedConfiguration is a library that helps with configuration management by serializing your project configurations in Yaml or Json.

### Simple example:
```csharp
[ConfigSection]
public class ConfigurationModel : IConfigurationModel
{
    public Person person { get; set; }
    public Person anotherPerson {get; set;}
}
```
```csharp
ConfigurationModel configurationModel = new()
{
    person = new()
    {
        name = "Bob",
        age = 68
    },
    anotherPerson = new()
    {
        name = "Anders",
        age = 60
    }
};
            
ConfigManager<ConfigurationModel> configManager = new(Consts.SAVE_FILE_PATH_YAML, SerializationFormat.Yaml, configurationModel);
configManager.Save();
```

## Wiki Sections:
1. [Instalation](https://github.com/LuanRoger/SerializedConfiguration/wiki/2.-Instalation)
2. [ConfigManager](https://github.com/LuanRoger/SerializedConfiguration/wiki/3.-ConfigManager)
3. [Sections](https://github.com/LuanRoger/SerializedConfiguration/wiki/4.-Sections)
4. [SerializationFormat](https://github.com/LuanRoger/SerializedConfiguration/wiki/5.-SerializationFormat)

## Links
- [Nuget](https://www.nuget.org/packages/SerializedConfig)
- [Github Pakcages](https://github.com/LuanRoger/SerializedConfiguration/packages)