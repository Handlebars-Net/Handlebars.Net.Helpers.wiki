# Custom DynamicLinq Block Helpers
These block helpers use [System.Linq.Dynamic.Core](https://github.com/zzzprojects/System.Linq.Dynamic.Core).

* Linq
* [Expression v1](#expression_v1)
* [Expression v2](#expression_v2)


---
## Expression_V1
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

## Expression_V2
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
{{#Expression modifyDate 'AddYears(1)'}}
```
**Returns**
```
2013-04-23T18:25:43.511Z
```