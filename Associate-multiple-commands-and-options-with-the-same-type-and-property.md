`[VerbName]` and `[OptionName]` attributes can be applied multiple times such as follows:

The following commands print out the same output:
```
yourapp add --firstname tarik --lastname guney --haslicense -a 33
```
```
yourapp add-person --fn tarik --lastname guney --haslicense -o 33
```

```c#
public class AddOptions : VerbOptionsBase
{
    [OptionName("firstname", Description = "First name of the person provided.")]
    [OptionName("fn", Description = "First name of the person provided.")]
    public string? FirstName { get; set; }
    [OptionName("lastname", Description = "Last name of the person provided.")]
    public string? LastName { get; set; }
    [OptionName("haslicense", Alias = "hs", Description = "Indicates whether the person has a driver license")]
    public bool? HasLicense { get; set; }
    [OptionName("age", Alias = "a")]
    [OptionName("old", Alias = "o")]
    public int Age { get; set; }
}
```
```c#
[VerbName("add", Description = "Adds a new person to the system.")]
[VerbName("add-person", Description = "Adds a new person to the system.")]
public class Add : VerbBase<AddOptions>
{
    private readonly IOutputWriter _outputWriter;
    public Add(IOutputWriter outputWriter)
    {
        _outputWriter = outputWriter;
    }
    
    public override VerbViewBase Run()
    {
        return new AddView(Options, _outputWriter);
    }
}
```