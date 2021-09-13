# Welcome to the SerializedConfiguration wiki!
SerializedConfiguration is a library that helps with configuration management by serializing your project configurations in Yaml or Json.

Example:
```csharp
[SectionClass]
public class ConfigurationModel : IConfigurationModel
{
    public Person person { get; set; }
    public Person anotherPerson {get; set;}
}
```
> Model class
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