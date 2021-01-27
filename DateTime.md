# DateTime Helpers

* [DateTime.Now](#now)
* [DateTime.UtcNow](#now)

---
## DateTime.Now
|||
|-|-|
|**Summary**|Return the current DateTime|
|**Returns**|The current DateTime or the current DateTime formatted to a string|
|**Remarks**|The `format` is optional.|
|||
|**Parameters**||
|_format_|The format to use, can be null|

### Example
**Context**
``` json
{
    "x": 
}
```
**Usage**
``` handlebars
{{DateTime.Now}}
{{DateTime.Now \"yyyy-MM-dd\"}}
```
**Returns**
``` html
2021-01-27T17:53:24.5382592+01:00
2021-01-27
```


