# Custom Enumerable Block Helpers
These block helpers allow for selecting, querying, filtering arrays, lists and collections.

* [Distinct](#distinct) `TODO`
* [DistinctBy](#distinctby) `TODO`
* [Filter](#filter) `TODO`
* IsEmpty
* [IsFirst](#isfirst) `TODO`
* [IsLast](#islast) `TODO`
* [Lookup](#lookup) `TODO`
* [OrderBy](#orderby) `TODO`
* [OrderByDescending](#orderbydescending) `TODO`
* [Page](#page) `TODO`
* [Reverse](#reverse) `TODO`
* [Select](#select) `TODO`
* [Skip](#skip)
* Sum
* [Sort](#sort) `TODO`
* [Take](#take) `TODO`

---
## Distinct
|||
|-|-|
|**Summary**|Return a collection of distinct elements from an array|
|**Returns**|Updated collection of distinct elements|
|**Remarks**|If object is not an array, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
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
{{#Distinct array}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Distinct}}

{{#Distinct badInput}}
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
## DistinctBy
|||
|-|-|
|**Summary**|Return a collection of distinct properties from an array|
|**Returns**|Updated collection of distinct elements|
|**Remarks**|If input is not an array, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
||If property is not found, this will return an empty array|
||If property exists in some elements, but not others, this will return only those elements that contain the property|
|||
|**Parameters**||
|_input_|Array of objects to make distinct|
|_property_|Property to match on|

### Example
**Context**
``` json
{
    "array": [
        {
            "id": 1,
            "name": "test1",
            "type": {
                "id": 5,
                "name": "type1"
            }
        },
        {
            "id": 2,
            "name": "test2",
            "type": {
                "id": 5,
                "name": "type1",
                "color": "blue"
            }
        },
        {
            "id": 3,
            "name": "test2",
            "type": {
                "id": 6,
                "name": "type2",
                "color": "red"
            }
        },
        {
            "id": 4,
            "name": "test3",
            "type": {
                "id": 7,
                "name": "type3",
                "color": "red"               
            }
        }
    ],
    "notArray": {
        "id": 1
    }
}
```
**Usage**
``` handlebars
<strong>Direct Property:</strong>
{{#DistinctBy array "name"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/DistinctBy}}

<strong>Nested Property:</strong>
{{#DistinctBy array "type.id"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.type.id}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/DistinctBy}}

<strong>Property Doesen't Exist:</strong>
{{#DistinctBy array "doesnotexist"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.id}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/DistinctBy}}

<strong>Property Exists in Some Elements:</strong>
{{#DistinctBy array "type.color"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.id}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/DistinctBy}}

<strong>Input Not an Array:</strong>
{{#DistinctBy notArray "id"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.id}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/DistinctBy}}
```
**Returns**
``` html
<strong>Direct Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: test1</li>
    <li>Value: test2</li>
    <li>Value: test3</li>
</ul>

<strong>Nested Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: 5</li>
    <li>Value: 6</li>
    <li>Value: 7</li>
</ul>

<strong>Property Doesen't Exist:</strong>
<strong>True</strong>
<ul>
</ul>

<strong>Property Exists in Some Elements:</strong>
<strong>True</strong>
<ul>
    <li>Value: 2</li>
    <li>Value: 3</li>
</ul>

<strong>Input Not an Array:</strong>
<strong>False</strong>
```

---
## Filter
|||
|-|-|
|**Summary**|Filters an array of objects given some expression|
|**Returns**|Array of matching objects|
|**Remarks**||
|||
|**Parameters**||
|_input_|Array to filter|
|_expression_|Expression to filter by|
|_ignoreCase_|Whether or not to ignore case, defaults to false|

### Example
**Context**
``` json
{
    "objects": [
        {
            "id": 1,
            "name": "test-1",
            "type": "thing",
            "moreData": "more",
            "meta": {
                "name": "data"
            }
        },
        {
            "id": 2,
            "name": "test-2",
            "type": "thing",
            "price": 100.0,
            "meta": {
                "name": "data"
            }
        },
        {
            "id": 3,
            "name": "test-3",
            "type": "something else"
        }
    ]
}
```
**Usage**
``` handlebars
<strong>result:</strong>
<ul>
    {{#Filter objects "type=thing"}}
        {{#each this}}
            {{#each this}}
                <li>Key: {{@key}}, Value: {{this}}</li>
            {{/each}}

        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Filter}}
</ul>

<ul>
    {{#Filter objects "meta.name=data"}}
        {{#each this}}
            {{#each this}}
                <li>Key: {{@key}}, Value: {{this}}</li>
            {{/each}}

        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Filter}}
</ul>

<ul>
    {{#Filter objects "meta.name=Data"}}
        {{#each this}}
            {{#each this}}
                <li>Key: {{@key}}, Value: {{this}}</li>
            {{/each}}

        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Filter}}
</ul>

<ul>
    {{#Filter objects "meta.name=data AND price > 10" true}}
        {{#each this}}
            {{#each this}}
                <li>Key: {{@key}}, Value: {{this}}</li>
            {{/each}}

        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Filter}}
</ul>

<ul>
    {{#Filter objects "(meta.name=data AND price > 10) OR id = 3" true}}
        {{#each this}}
            {{#each this}}
                <li>Key: {{@key}}, Value: {{this}}</li>
            {{/each}}

        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Filter}}
</ul>
```
**Returns**
``` html
<strong>result:</strong>
<ul>
    <li>Key: id, Value: 1</li>
    <li>Key: name, Value: test-1</li>
    <li>Key: type, Value: thing</li>
    <li>Key: moreData, Value: more</li>
    <li>Key: meta, Value: System.Dynamic.System.Collections.Generic.Dictionary`2[System.String,System.Object]</li>

    <li>Key: id, Value: 2</li>
    <li>Key: name, Value: test-2</li>
    <li>Key: type, Value: thing</li>
    <li>Key: price, Value: 100</li>
    <li>Key: meta, Value: System.Dynamic.System.Collections.Generic.Dictionary`2[System.String,System.Object]</li>
</ul>

<ul>
    <li>Key: id, Value: 1</li>
    <li>Key: name, Value: test-1</li>
    <li>Key: type, Value: thing</li>
    <li>Key: moreData, Value: more</li>
    <li>Key: meta, Value: System.Dynamic.System.Collections.Generic.Dictionary`2[System.String,System.Object]</li>

    <li>Key: id, Value: 2</li>
    <li>Key: name, Value: test-2</li>
    <li>Key: type, Value: thing</li>
    <li>Key: price, Value: 100</li>
    <li>Key: meta, Value: System.Dynamic.System.Collections.Generic.Dictionary`2[System.String,System.Object]</li>
</ul>

<ul>
    <li>Failed to find match</li>
</ul>

<ul>
    <li>Key: id, Value: 2</li>
    <li>Key: name, Value: test-2</li>
    <li>Key: type, Value: thing</li>
    <li>Key: price, Value: 100</li>
    <li>Key: meta, Value: System.Dynamic.System.Collections.Generic.Dictionary`2[System.String,System.Object]</li>
</ul>

<ul>
    <li>Key: id, Value: 2</li>
    <li>Key: name, Value: test-2</li>
    <li>Key: type, Value: thing</li>
    <li>Key: price, Value: 100</li>
    <li>Key: meta, Value: System.Dynamic.System.Collections.Generic.Dictionary`2[System.String,System.Object]</li>

    <li>Key: id, Value: 3</li>
    <li>Key: name, Value: test-3</li>
    <li>Key: type, Value: something else</li>
</ul>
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

### Example
**Context**
``` json
{
    "array": [
        "one",
        "two",
        "three"
    ]
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{#IsFirst array "one"}}
    <strong>True</strong>
{{else}}
    <strong>False</strong>
{{/IsFirst}}

{{#IsFirst array "two"}}
    <strong>True</strong>
{{else}}
    <strong>False</strong>
{{/IsFirst}}
```
**Returns**
``` html
<strong>result:</strong>
<strong>True</strong>

<strong>False</strong>
```

---
## IsLast
|||
|-|-|
|**Summary**|Determine whether or not the object passed in is the last element in the passed in array|
|**Returns**|Whether or not the object is the last element in the array|
|**Remarks**||
|||
|**Parameters**||
|_array_|Array of objects to inspect|
|_object_|Object to match on|

### Example
**Context**
``` json
{
    "array": [
        "one",
        "two",
        "three"
    ]
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{#IsLast array "one"}}
    <strong>True</strong>
{{else}}
    <strong>False</strong>
{{/IsLast}}

{{#IsLast array "three"}}
    <strong>True</strong>
{{else}}
    <strong>False</strong>
{{/IsLast}}
```
**Returns**
``` html
<strong>result:</strong>
<strong>False</strong>

<strong>True</strong>
```

---
## Lookup
|||
|-|-|
|**Summary**|Pull object by key or index from a dynamic object or array|
|**Returns**|Object that is found|
|**Remarks**||
|||
|**Parameters**||
|_input_|Object/array to pull from|
|_lookup_|Key/index to look for|

### Example
**Context**
``` json
{
    "objects": {
        "thing1": {
            "id": 1,
            "name": "test-1"
        },
        "thing2": {
            "id": 2,
            "name": "test-2"
        },
        "thing3": {
            "id": 3,
            "name": "test-3"
        }
    }
}
```
**Usage**
``` handlebars
<strong>result:</strong>
<ul>
    {{#Lookup objects "thing1"}}
        {{#each this}}
            <li>Key: {{@key}}, Value: {{this}}</li>
        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Lookup}}
</ul>
<ul>
    {{#Lookup objects "thing2"}}
        {{#each this}}
            <li>Key: {{@key}}, Value: {{this}}</li>
        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Lookup}}
</ul>
<ul>
    {{#Lookup objects "something"}}
        {{#each this}}
            <li>Key: {{@key}}, Value: {{this}}</li>
        {{/each}}
    {{else}}
        <li>Failed to find match</li>
    {{/Lookup}}
</ul>
```
**Returns**
``` html
<strong>result:</strong>
<ul>
    <li>Key: id, Value: 1</li>
    <li>Key: name, Value: test-1</li>
</ul>
<ul>
    <li>Key: id, Value: 2</li>
    <li>Key: name, Value: test-2</li>
</ul>
<ul>
    <li>Failed to find match</li>
</ul>
```

---
## OrderBy
|||
|-|-|
|**Summary**|Return a collection of elements ordered sequentially by the matching property value|
|**Returns**|A sequenced collection of elements|
|**Remarks**|If object is not an array, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
||If property is not found, this will return the original collection|
|||
|**Parameters**||
|_input_|Array of elements to sequence|
|_property_|Property to match on|

### Example
**Context**
``` json
{
    "array": [
        {
            "id": 3,
            "name": "test3",
            "price": 10.50,
            "type": {
                "id": 5,
                "name": "type1"
            }
        },
        {
            "id": 1,
            "name": "test1",
            "price": 60.90,
            "type": {
                "id": 6,
                "name": "type2"
            }
        },
        {
            "id": 2,
            "name": "test2",
            "price": 30.00,
            "type": {
                "id": 7,
                "name": "type1"
            }
        },
        {
            "id": 4,
            "name": "test4",
            "price": 110.00,
            "type": {
                "id": 5,
                "name": "type3"              
            }
        }
    ],
    "notArray": {
        "id": 1
    }
}
```
**Usage**
``` handlebars
<strong>result:</strong>
<strong>Direct String Property:</strong>
{{#OrderBy array "name"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderBy}}

<strong>Direct Decimal Property:</strong>
{{#OrderBy array "price"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderBy}}

<strong>Nested Property Result:</strong>
{{#OrderBy array "type.id"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderBy}}

<strong>Property Doesen't Exist Result:</strong>
{{#OrderBy array "doesnotexist"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderBy}}

<strong>Input Not an Array Result:</strong>
{{#OrderBy notArray "id"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderBy}}
```
**Returns**
``` html
<strong>Direct String Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: test1</li>
    <li>Value: test2</li>
    <li>Value: test3</li>
    <li>Value: test4</li>
</ul>

<strong>Direct Decimal Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: test3</li>
    <li>Value: test2</li>
    <li>Value: test1</li>
    <li>Value: test4</li>
</ul>

<strong>Nested Property Result:</strong>
<strong>True</strong>
<ul>
    <li>Value: test3</li>
    <li>Value: test4</li>
    <li>Value: test1</li>
    <li>Value: test2</li>
</ul>

<strong>Property Doesen't Exist Result:</strong>
<strong>True</strong>
<ul>
    <li>Value: test3</li>
    <li>Value: test1</li>
    <li>Value: test2</li>
    <li>Value: test4</li>
</ul>

<strong>Input Not an Array Result:</strong>
<strong>False</strong>
```

---
## OrderByDescending
|||
|-|-|
|**Summary**|Return a collection of elements in descending order by the matching property value|
|**Returns**|A sequenced collection of elements|
|**Remarks**|If object is not an array, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
||If property is not found, this will return the original collection|
|||
|**Parameters**||
|_input_|Array of elements to sequence|
|_property_|Property to match on|

### Example
**Context**
``` json
{
    "array": [
        {
            "id": 3,
            "name": "test3",
            "price": 10.50,
            "type": {
                "id": 5,
                "name": "type1"
            }
        },
        {
            "id": 1,
            "name": "test1",
            "price": 60.90,
            "type": {
                "id": 6,
                "name": "type2"
            }
        },
        {
            "id": 2,
            "name": "test2",
            "price": 30.00,
            "type": {
                "id": 7,
                "name": "type1"
            }
        },
        {
            "id": 4,
            "name": "test4",
            "price": 110.00,
            "type": {
                "id": 5,
                "name": "type3"              
            }
        }
    ],
    "notArray": {
        "id": 1
    }
}
```
**Usage**
``` handlebars
<strong>result:</strong>
<strong>Direct String Property:</strong>
{{#OrderByDescending array "name"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderByDescending}}

<strong>Direct Decimal Property:</strong>
{{#OrderByDescending array "price"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderByDescending}}

<strong>Nested Property Result:</strong>
{{#OrderByDescending array "type.id"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderByDescending}}

<strong>Property Doesen't Exist Result:</strong>
{{#OrderByDescending array "doesnotexist"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderByDescending}}

<strong>Input Not an Array Result:</strong>
{{#OrderByDescending notArray "id"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.name}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/OrderByDescending}}
```
**Returns**
``` html
<strong>Direct String Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: test4</li>
    <li>Value: test3</li>
    <li>Value: test2</li>
    <li>Value: test1</li>
</ul>

<strong>Direct Decimal Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: test4</li>
    <li>Value: test1</li>
    <li>Value: test2</li>
    <li>Value: test3</li>
</ul>

<strong>Nested Property Result:</strong>
<strong>True</strong>
<ul>
    <li>Value: test2</li>
    <li>Value: test1</li>
    <li>Value: test3</li>
    <li>Value: test4</li>
</ul>

<strong>Property Doesen't Exist Result:</strong>
<strong>True</strong>
<ul>
    <li>Value: test3</li>
    <li>Value: test1</li>
    <li>Value: test2</li>
    <li>Value: test4</li>
</ul>

<strong>Input Not an Array Result:</strong>
<strong>False</strong>
```

---
## Page
|||
|-|-|
|**Summary**|Return a collection of elements from an array, skipping N elements|
|**Returns**|A single page worth of elements|
|**Remarks**|If object is not an array, if page number is not passed in, or if page number or countPerPage are <= 0, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
|||
|**Parameters**||
|_array_|Array of objects to evaluate|
|_pageNumber_|Page number|
|_countPerPage_|Number of elements per page, default 0|

### Example
**Context**
``` json
{
    "array": [
        "one",
        "two",
        "three",
        "four",
        "five"
    ],
    "badInput": {
        "something": true
    }
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{#Page array 2 2}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Page}}

{{#Page badInput 1 3}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Page}}

{{#Page array 1 -1}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Page}}

{{#Page array 0 2}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Page}}
```
**Returns**
``` html
<strong>result:</strong>
<strong>True</strong>
<ul>
    <li>Value: three</li>
    <li>Value: four</li>
</ul>

<strong>False</strong>

<strong>False</strong>

<strong>False</strong>
```

---
## Reverse
|||
|-|-|
|**Summary**|Reverses the order of an array|
|**Returns**|An array with the element order reversed|
|**Remarks**|If object is not an array, if page number is not passed in, or if page number or countPerPage are <= 0, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
|||
|**Parameters**||
|_input_|Array of elements to reverse|

### Example
**Context**
``` json
{
    "array": [
        "one",
        "two",
        "three",
        "four",
        "five"
    ],
    "badInput": {
        "something": true
    }
}
```
**Usage**
``` handlebars
<strong>Result:</strong>
{{#Reverse array}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Reverse}}

<strong>Input Not an Array Result:</strong>
{{#Reverse badInput}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Reverse}}
```
**Returns**
``` html
<strong>Result:</strong>
<strong>True</strong>
<ul>
    <li>Value: five</li>
    <li>Value: four</li>
    <li>Value: three</li>
    <li>Value: two</li>
    <li>Value: one</li>
</ul>

<strong>Input Not an Array Result:</strong>
<strong>False</strong>
```

## Select
|||
|-|-|
|**Summary**|Return a collection of properties from an array|
|**Returns**|Updated collection of elements|
|**Remarks**|If input is not an array, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
||If property is not found, this will return an empty array|
|||
|**Parameters**||
|_input_|Array of objects to search|
|_property_|Property to match on|

### Example
**Context**
``` json
{
    "array": [
        {
            "id": 1,
            "name": "test1",
            "type": {
                "id": 5,
                "name": "type1"
            }
        },
        {
            "id": 2,
            "name": "test2",
            "type": {
                "id": 5,
                "name": "type1",
                "color": "blue"
            }
        },
        {
            "id": 3,
            "name": "test2",
            "type": {
                "id": 6,
                "name": "type2",
                "color": "red"
            }
        },
        {
            "id": 4,
            "name": "test3",
            "type": {
                "id": 7,
                "name": "type3",
                "color": "red"               
            }
        }
    ],
    "notArray": {
        "id": 1
    }
}
```
**Usage**
``` handlebars
<strong>Direct Property:</strong>
{{#Select array "name"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Select}}

<strong>Object Property:</strong>
{{#Select array "type"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this.id}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Select}}

<strong>Nested Property:</strong>
{{#Select array "type.name"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Select}}

<strong>Property Exists in Some Elements:</strong>
{{#Select array "type.color"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Select}}

<strong>Property Doesen't Exist:</strong>
{{#Select array "doesnotexist"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Select}}

<strong>Input Not an Array:</strong>
{{#Select notArray "id"}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Select}}
```
**Returns**
``` html
<strong>Direct Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: test1</li>
    <li>Value: test2</li>
    <li>Value: test2</li>
    <li>Value: test3</li>
</ul>

<strong>Object Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: 5</li>
    <li>Value: 5</li>
    <li>Value: 6</li>
    <li>Value: 7</li>
</ul>

<strong>Nested Property:</strong>
<strong>True</strong>
<ul>
    <li>Value: type1</li>
    <li>Value: type1</li>
    <li>Value: type2</li>
    <li>Value: type3</li>
</ul>

<strong>Property Exists in Some Elements:</strong>
<strong>True</strong>
<ul>
    <li>Value: blue</li>
    <li>Value: red</li>
    <li>Value: red</li>
</ul>

<strong>Property Doesen't Exist:</strong>
<strong>True</strong>
<ul>
</ul>

<strong>Input Not an Array:</strong>
<strong>False</strong>

```

---
## Skip
|||
|-|-|
|**Summary**|Return a collection of elements from an array, skipping N elements|
|**Returns**|Collection of elements, minus the ones that were skipped|
|**Remarks**|If object is not an array, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
|||
|**Parameters**||
|_array_|Array of objects to evaluate|
|_skipN_|Number of elements to skip|

### Example
**Context**
``` json
{
    "array": [
        "one",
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
{{#Skip array 2}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Skip}}

{{#Skip badInput 1}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Skip}}
```
**Returns**
``` html
<strong>result:</strong>
<strong>True</strong>
<ul>
    <li>Value: three</li>
</ul>

<strong>False</strong>
```

---
## Sort
|||
|-|-|
|**Summary**|Sort an array of elements|
|**Returns**|A sorted array|
|**Remarks**|If object is not an array, if page number is not passed in, or if page number or countPerPage are <= 0, this will drop into the else block.|
||This only works with arrays of simple types(string, numeric, bool, etc..). Sorting non-simple types will return an empty array.|
|||
|**Parameters**||
|_input_|Array of elements to sort|

### Example
**Context**
``` json
{
    "stringArray": [
        "one",
        "two",
        "three",
        "four",
        "five"
    ],
    "numericArray": [
        5,
        3,
        4,
        1,
        2
    ],
    "objectArray": [
        {
            "id": 2
        },
        {
            "id": 1
        }
    ],
    "badInput": {
        "something": true
    }
}
```
**Usage**
``` handlebars
<strong>String Array:</strong>
{{#Sort stringArray}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Sort}}

<strong>Numeric Array:</strong>
{{#Sort numericArray}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Sort}}

<strong>Object Array:</strong>
{{#Sort objectArray}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Sort}}

<strong>Input Not an Array:</strong>
{{#Sort badInput}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Sort}}
```
**Returns**
``` html
<strong>String Array:</strong>
<strong>True</strong>
<ul>
    <li>Value: five</li>
    <li>Value: four</li>
    <li>Value: one</li>
    <li>Value: three</li>
    <li>Value: two</li>
</ul>

<strong>Numeric Array:</strong>
<strong>True</strong>
<ul>
    <li>Value: 1</li>
    <li>Value: 2</li>
    <li>Value: 3</li>
    <li>Value: 4</li>
    <li>Value: 5</li>
</ul>

<strong>Object Array:</strong>
<strong>True</strong>
<ul>
</ul>

<strong>Input Not an Array:</strong>
<strong>False</strong>
```

---
## Take
|||
|-|-|
|**Summary**|Return a collection of N elements from an array|
|**Returns**|Collection of N elements|
|**Remarks**|If object is not an array, this will drop into the else block. **Note**: this can be used with an array of maps/objects, it does not need to be an array of simple types(string, numeric, bool, etc..)|
|||
|**Parameters**||
|_array_|Array of objects to evaluate|
|_takeN_|Number of elements to return|

### Example
**Context**
``` json
{
    "array": [
        "one",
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
{{#Take array 2}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Take}}

{{#Take badInput 1}}
    <strong>True</strong>
    <ul>
    {{#each this}}
        <li>Value: {{this}}</li>
    {{/each}}
    </ul>
{{else}}
    <strong>False</strong>
{{/Take}}
```
**Returns**
``` html
<strong>result:</strong>
<strong>True</strong>
<ul>
    <li>Value: one</li>
    <li>Value: two</li>
</ul>

<strong>False</strong>
```