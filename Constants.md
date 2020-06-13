# Custom Constants Helpers
These helpers provide some simple constants.
_Note that always the full name should used for these helpers_

* `Constants.Math.PI`
* `Constants.Math.E`

### Note for Handlebars.CSharp.Helpers
If you are using the [Handlebars.CSharp.Helpers](https://www.nuget.org/packages/Handlebars.CSharp.Helpers) package, you **NEED** to surround these helpers with `[` and `]` if these are used as a normal helper because [Handlebars.CSharp](https://github.com/zjklee/Handlebars.CSharp) follows the rules from [handlebarsjs Identifier](https://handlebarsjs.com/guide/expressions.html#literal-segments more strictly.