# Custom DynamicLinq Block Helpers
These block helpers use [System.Linq.Dynamic.Core](https://github.com/zzzprojects/System.Linq.Dynamic.Core).

* Linq
* [Expression v1](#expression v1)
* [Expression v2](#expression v2)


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
{{#Expression '1 + 2'}}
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
var record = {
  "
}
```

**Usage**
``` handlebars
{{#Expression '1 + 2'}}
```
**Returns**
```
3
```