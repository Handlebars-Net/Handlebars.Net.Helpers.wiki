# Custom Url Helpers
These helpers provide some ability to manage strings for use within a url.

* [Url.DecodeUri](#decodeuri)
* [Url.EncodeUri](#encodeuri)
* [Url.StripProtocol](#stripprotocol)

---
## Url.DecodeUri
|||
|-|-|
|**Summary**|Decode a uri encoded string|
|**Returns**|decoded string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Uri encoded string|

### Example
**Context**
``` json
{
    "value": "arinet%2FHandlebarDocs%2Fblob%2Fmaster%2FcustomHelpers%2Furl.md%23decodeuri"
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{Url.DecodeUri value}}
{{Url.DecodeUri "%2Fsearch%2Finventory%2Fbrand%2FPolaris+Industries%2Fsort%2Fbest-match"}}
```
**Returns**
``` html
<strong>result:</strong>
arinet/HandlebarDocs/blob/master/customHelpers/url.md#decodeuri
/search/inventory/brand/Polaris Industries/sort/best-match
```

---
## Url.EncodeUri
|||
|-|-|
|**Summary**|Uri encode a string|
|**Returns**|Uri encoded string|
|**Remarks**||
|||
|**Parameters**||
|_str_|String to encode|

### Example
**Context**
``` json
{
    "value": "arinet/HandlebarDocs/blob/master/customHelpers/url.md#encodeuri"
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{Url.EncodeUri value}}
{{Url.EncodeUri "/search/inventory/brand/Polaris Industries/sort/best-match"}}
```
**Returns**
``` html
<strong>result:</strong>
arinet%2FHandlebarDocs%2Fblob%2Fmaster%2FcustomHelpers%2Furl.md%23encodeuri
%2Fsearch%2Finventory%2Fbrand%2FPolaris+Industries%2Fsort%2Fbest-match
```

---
## Url.StripProtocol
|||
|-|-|
|**Summary**|Remove protocol from url|
|**Returns**|Protocol free url|
|**Remarks**||
|||
|**Parameters**||
|_str_|Url to remove protocol from|

### Example
**Context**
``` json
{
    "value": "https://github.com/arinet/HandlebarDocs/blob/master/customHelpers/url.md#stripprotocol"
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{Url.StripProtocol value}}
{{Url.StripProtocol "https://www.duluthlawnandsport.com/s/search/inventory/brand/Polaris%20Industries/sort/best-match"}}
```
**Returns**
``` html
<strong>result:</strong>
//github.com/arinet/HandlebarDocs/blob/master/customHelpers/url.md#stripprotocol
//www.duluthlawnandsport.com/s/search/inventory/brand/Polaris%20Industries/sort/best-match
```