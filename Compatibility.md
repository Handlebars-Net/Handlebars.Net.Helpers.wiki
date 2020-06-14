# Handlebars.CSharp.Helpers

1. If you are using the Handlebars.CSharp.Helpers package, you NEED to surround these helpers with `[` and `]` if these are used as a normal helper because Handlebars.CSharp follows the rules from [handlebarsjs Identifier Definition](https://handlebarsjs.com/guide/expressions.html#literal-segments) more strictly. However when using the helpers as block-helpers, you need to apply fix **2** as described below.

2. An alternative could also be to set the `PrefixSeparator` to a different value like `-`.
