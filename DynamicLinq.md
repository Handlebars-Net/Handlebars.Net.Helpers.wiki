# Custom DynamicLinq Helpers
These block helpers use [System.Linq.Dynamic.Core](https://github.com/zzzprojects/System.Linq.Dynamic.Core).

* [DynamicLinq.Expression v1](#expression-v1)
* [Linq / DynamicLinq.Expression v2](#expression-v2)
* All
* . . .
* [DynamicLinq.FirstOrDefault](#firstordefault)
* ...
* [DynamicLinq.Where](#where)

## :exclamation: Breaking changes

### 2.5.0
A breaking change is introduced which is related to System.Linq.Dynamic.Core DynamicLinq ([CVE](https://github.com/zzzprojects/System.Linq.Dynamic.Core/issues/867)).

The NuGet Handlebars.Net.Helpers.DynamicLinq will not be loaded automatically anymore.
You need to allow this via the configuration.
In addition, an extra configuration setting is added to allow the use of `ToString` and `Equals` on an `object`.

Example:
``` c#
var handlebarsContext = HandlebarsDotNet.Handlebars.Create();
HandlebarsHelpers.Register(handlebarsContext, o =>
{
    o.DynamicLinqHelperOptions = new HandlebarsDynamicLinqHelperOptions
    {
        Allow = true,
        AllowEqualsAndToStringMethodsOnObject = true
    };
});
```



---
## Expression V1
|||
|-|-|
|**Summary**|Execute an expression|
|**Returns**|Result from the expression|
|||
|**Parameters**||
|_expression_|The dynamic expression to execute|

### Example
**Context**
N/A

**Usage**
``` handlebars
{{Expression '1 + 2'}}
```
**Returns**
```
3
```

## Expression V2
|||
|-|-|
|**Summary**| Execute an dynamic expression on an object |
|**Returns**| Result from the expression |
|||
|**Parameters**||
|_object_|The source object|
|_expression_|The dynamic expression to execute|

### Example
**Context**
``` json
{
    "modifyDate": "2012-04-23T18:25:43.511Z"
}
```

**Usage**
``` handlebars
{{Expression modifyDate 'AddYears(1)'}}
```

or

``` handlebars
{{Linq modifyDate 'AddYears(1)'}}
```

**Returns**
```
2013-04-23T18:25:43.511Z
```

## FirstOrDefault
|||
|-|-|
|**Returns**| Returns the first element of a sequence, or a default value if no element is found. |
|||
|**Parameters**||
|_object_| The source object |
|_expression_| The dynamic linq predicate (optional) |

### Example
**Context**
``` json
{
  "data": [
    "stef",
    "test",
    "other"
  ]
}
```

**Usage**
``` handlebars
{{DynamicLinq.FirstOrDefault data 'Contains("e")'}}
```
**Returns**
```
"stef"
```

## Where
|||
|-|-|
|**Returns**| Filters a sequence of values based on a predicate. |
|||
|**Parameters**||
|_object_| The source object |
|_expression_| The dynamic linq predicate (optional) |

### Example
**Context**
``` json
{
  "data": [
    "stef",
    "test",
    "other"
  ]
}
```

**Usage**
``` handlebars
{{DynamicLinq.Where data 'Contains("e")'}}
```
**Returns**
```
"stef", "test"
```