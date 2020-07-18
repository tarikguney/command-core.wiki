In many libraries, using attributes to define the default values of properties is common practice. Such as `[DefaultValue=1]`, but CommandCore is leveraging a new C# syntax, which allows you to set a property right from where it is defined without explicitly creating a private backing field. 

If you look at the `LastName` and `FirstName` properties below, you can see how default values are set for the fields that are not passed as part of the command's arguments from the console.

```
public class AddOptions : VerbOptionsBase
{
    [OptionName("firstname", Description = "First name of the person provided.")]
    [OptionName("fn", Description = "First name of the person provided.")]
    public string? FirstName { get; set; } = "tarik";
    [OptionName("lastname", Description = "Last name of the person provided.")]
    public string? LastName { get; set; } = "guney";
    [OptionName("haslicense", Alias = "hs", Description = "Indicates whether the person has a driver license")]
    public bool? HasLicense { get; set; }
    [OptionName("age", Alias = "a")]
    [OptionName("old", Alias = "o")]
    public int Age { get; set; }
}
```