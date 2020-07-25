The changelog of every new release can be found down below. Unfortunately, this page was created late in the development, so does not have changelog information for versions below 1.4.0-x.

## 1.4.0-beta.1

Introduced array support. A verb can not accept multiple values and they will be parsed into an array in the options properties.

```
todo delete -id 1 2 3
```

In the `DeleteOptions` class, you can now have `[OptionName("id")]public string[] Ids {get;set;}`. Collections are supported too: `[OptionName("id")]public IReadOnlyList<string> Ids {get;set;}`