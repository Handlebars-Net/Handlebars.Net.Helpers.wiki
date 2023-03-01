# Custom DynamicLinq Block Helpers
These block helpers use [System.Linq.Dynamic.Core](https://github.com/zzzprojects/System.Linq.Dynamic.Core).

* Linq
* [Expression v1](#expression_v1)
* [Expression v2](#expression_v2)


---
## Expression V1
|||
|-|-|
|**Summary**|Execute an expression|
|**Returns**|Result from the expression|

|||
|**Parameters**||
|_array_|Array of objects to make distinct|

### Example
**Context**
``` json
{
    "array": [
        "one",
        "two",
        "two",
        "two",
        "three"
    ],
    "badInput": {
        "something": true
    }
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{#Enumerable.Distinct array}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Distinct}}

{{#Enumerable.Distinct badInput}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Distinct}}
```
**Returns**
``` html
<strong>result:</strong>
<strong>True</strong>
<ul>
    <li>Value: one</li>
    <li>Value: two</li>
    <li>Value: three</li>
</ul>

<strong>False</strong>
```

---
## IsFirst
|||
|-|-|
|**Summary**|Determine whether or not the object passed in is the first element in the passed in array|
|**Returns**|Whether or not the object is the first element in the array|
|**Remarks**||
|||
|**Parameters**||
|_array_|Array of objects to inspect|
|_object_|Object to match on|
