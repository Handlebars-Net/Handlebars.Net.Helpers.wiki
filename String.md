# Custom String Helpers
These helpers provide some ability to do string manipulation.

* [String.Append / String.Concat](#append)
* [String.Base64Decode](#base64decode)
* [String.Base64Encode](#base64encode)
* String.Camelcase
* String.Capitalize
* String.Contains
* [String.Ellipsis](#ellipsis)
* String.IsString
* [String.Join](#join)
* [String.Lowercase](#lowercase)
* [String.Occurrences](#occurrences) `TODO`
* String.PascalCase
* [String.PadLeft](#padleft) `TODO`
* [String.PadRight](#padright) `TODO`
* [String.Prepend](#prepend)
* String.Remove
* String.Repeat
* [String.Replace](#replace)
* [String.Reverse](#reverse)
* String.Split
* String.StartsWith
* [String.Titlecase](#titlecase)
* [String.Trim](#trim)
* [String.TrimLeft](#trimleft)
* [String.TrimRight](#trimright)
* [String.Truncate](#truncate)
* [String.TruncateWords](#truncatewords) `TODO`
* [String.Uppercase](#uppercase)
* [String.Format](#format)

---
## Append
|||
|-|-|
|**Summary**|Append one string to another|
|**Returns**|Appened string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|
|_suffix_|String to append|

### Example
**Context**
``` json
{
    "a": "Lorem ipsum dolor sit amet",
    "b": ", consectetur adipiscing elit. Vivamus lacinia urna lectus."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringAppend a b}}
{{StringAppend a " or something"}}
{{StringAppend "something or" " another"}}
```
**Returns**
``` html
<strong>result:</strong>
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia urna lectus.
Lorem ipsum dolor sit amet or something
something or another
```
---
## String.Base64Decode
|||
|-|-|
|**Summary**|Base64 decode string|
|**Returns**|Decoded string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base64 encoded string to decode|

### Example
**Context**
``` json
{
    "value": "TG9yZW0gaXBzdW0gZG9sb3Igc2l0IGFtZXQsIGNvbnNlY3RldHVyIGFkaXBpc2NpbmcgZWxpdC4gVml2YW11cyBsYWNpbmlhIHVybmEgbGVjdHVzLg=="
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{String.Base64Decode value}}
{{String.Base64Decode "c29tZXRoaW5nIHdpY2tlZCB0aGlzIHdheSBjb21lcw=="}}
```
**Returns**
``` html
<strong>result:</strong>
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia urna lectus.
something wicked this way comes
```

---
## Base64Encode
|||
|-|-|
|**Summary**|Base64 encode string|
|**Returns**|Base64 encoded string|
|**Remarks**||
|||
|**Parameters**||
|_str_|String to Baes64 encode|

### Example
**Context**
``` json
{
    "value": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia urna lectus."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{String.Base64Encode value}}
{{String.Base64Encode "something wicked this way comes"}}
```
**Returns**
``` html
<strong>result:</strong>
TG9yZW0gaXBzdW0gZG9sb3Igc2l0IGFtZXQsIGNvbnNlY3RldHVyIGFkaXBpc2NpbmcgZWxpdC4gVml2YW11cyBsYWNpbmlhIHVybmEgbGVjdHVzLg==
c29tZXRoaW5nIHdpY2tlZCB0aGlzIHdheSBjb21lcw==
```
---
## Ellipsis
|||
|-|-|
|**Summary**|Truncate a long string and append a ellipsis(...)|
|**Returns**|Truncated string|
|**Remarks**||
|||
|**Parameters**||
|_str_|String to truncate|
|_limit_|Max number of characters in final string(excluding ellipsis)|

### Example
**Context**
``` json
{
    "value": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia urna lectus."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringEllipsis value 10}}
{{StringEllipsis "something" 5}}
```
**Returns**
``` html
<strong>result:</strong>
Lorem ipsu...
somet...
```

---
## Join
|||
|-|-|
|**Summary**|Join multiple strings together separated by the specified separator|
|**Returns**|Joined string|
|**Remarks**|Can be passed either an array of strings or a set of strings as arguments|
|||
|**Parameters**||
|_strArray_|strings to join|
|_separator_|Separator to used to delimit strings, default is an empty string|

### Example
**Context**
``` json
{
    "stringArray": [
        "Lorem",
        "ipsum",
        "dolor",
        "sit",
        "amet"
    ]
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringJoin stringArray " "}}
{{StringJoin stringArray}}
{{StringJoin "Lorem" "ipsum" "dolor" "sit" "amet" " "}}
{{StringJoin "Lorem" "ipsum" "dolor" "sit" "amet" ""}}
{{StringJoin "Lorem" "ipsum" "dolor" "sit" "amet"}}
```
**Returns**
``` html
<strong>result:</strong>
Lorem ipsum dolor sit amet
Loremipsumdolorsitamet
Lorem ipsum dolor sit amet
Loremipsumdolorsitamet
Loremametipsumametdolorametsit
```

> **NOTE:** The last call in the examples, if you pass in multiple strings instead of a string array, and there are more than **two** strings passed in, it treats the final string as the separator/delimiator. This means that if you tried
`{{StringJoin "Lorem" "ipsum" "dolor" "sit" "amet"}}` and wanted to get back `Loremipsumdolorsitamet`, then you would actually need to add one more string to your list; ex: `{{StringJoin "Lorem" "ipsum" "dolor" "sit" "amet" ""}}`



---
## Lowercase
|||
|-|-|
|**Summary**|Convert string to lowercase|
|**Returns**|Lowercase string|
|**Remarks**||
|||
|**Parameters**||
|_str_|input|

### Example
**Context**
``` json
{
    "value": "Some String WITH lots of UPPERCASE letters."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringLowercase value}}
{{StringLowercase "SOMETHING"}}
```
**Returns**
``` html
<strong>result:</strong>
some string with lots of uppercase letters.
something
```

---
## Occurrences
|||
|-|-|
|**Summary**|Count number of times a substring appears in base string|
|**Returns**|Number of times string occurred|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|
|_substring_|String to match|
|_ignoreCase_|Whether or not to ignore case, defaults to false|

### Example
**Context**
``` json
{
    "value": "Some string with multiple SubStrings.",
    "match": "string",
    "ignoreCase": true
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringOccurrences value match}}
{{StringOccurrences value match ignoreCase}}
{{StringOccurrences value "string"}}
{{StringOccurrences value "string" true}}
{{StringOccurrences "something somewhere" "some"}}
```
**Returns**
``` html
<strong>result:</strong>
1
2
1
2
2
```
---
## PadLeft
|||
|-|-|
|**Summary**|Pad left input string with the padding character for a specified total length.|
|**Returns**|Left padded string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|
|_totalWidth_|The number of characters in the resulting string|
|_paddingChar_|Padding character (not more than 1)|

### Example
**Context**
``` json
{
    "value": "pad-me"
}
```
**Usage**
``` handlebars
<strong>result:</strong>
1. {{StringPadLeft value 10 "0"}}
2. {{StringPadLeft value "10" "0"}}
3. {{StringPadLeft "custom-string" 15 "0"}}
4. {{StringPadLeft value 15 "more-than-1-chars"}}
5. {{StringPadLeft "custom-string" 15 "more-than-1-chars"}}
```
**Returns**
``` html
<strong>result:</strong>
1. 0000pad-me
2. 0000pad-me
3. 000custom-string
4. pad-me
5. custom-string

```
---
## PadRight
|||
|-|-|
|**Summary**|Pad right input string with the padding character for a specified total length.|
|**Returns**|Right padded string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|
|_totalWidth_|The number of characters in the resulting string|
|_paddingChar_|Padding character (not more than 1)|

### Example
**Context**
``` json
{
    "value": "pad-me"
}
```
**Usage**
``` handlebars
<strong>result:</strong>
1. {{StringPadRight value 10 "0"}}
2. {{StringPadRight value "10" "0"}}
3. {{StringPadRight "custom-string" 15 "0"}}
4. {{StringPadRight value 15 "more-than-1-chars"}}
5. {{StringPadRight "custom-string" 15 "more-than-1-chars"}}
```
**Returns**
``` html
<strong>result:</strong>
1. pad-me0000
2. pad-me0000
3. custom-string000
4. pad-me
5. custom-string

```
---
## Prepend
|||
|-|-|
|**Summary**|Prepend one string to another|
|**Returns**|Prepend string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|
|_prefix_|String to prepend|

### Example
**Context**
``` json
{
    "a": "Lorem ipsum dolor sit amet",
    "b": ", consectetur adipiscing elit. Vivamus lacinia urna lectus."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringPrepend b a}}
{{StringPrepend a "something or "}}
{{StringPrepend "another" "something or "}}
```
**Returns**
``` html
<strong>result:</strong>
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia urna lectus.
something or Lorem ipsum dolor sit amet
something or another
```

---
## Replace
|||
|-|-|
|**Summary**|Replace matching substrings within a string with something else.|
|**Returns**|Replaced string|
|**Remarks**|Not case-insensitive|
|||
|**Parameters**||
|_str_|Base string|
|_a_|String to match|
|_b_|Replacement

### Example
**Context**
``` json
{
    "value": "Some string with multiple Substrings.",
    "match": "string",
    "replacement": "value"
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringReplace value match replacement}}
{{StringReplace value match "test"}}
{{StringReplace value "string" "test"}}
{{StringReplace value "string" replacement}}
{{StringReplace "something somewhere" "some" "test"}}
```
**Returns**
``` html
<strong>result:</strong>
Some value with multiple Subvalues.
Some test with multiple Subtests.
Some test with multiple Subtests.
Some value with multiple Subvalues.
testthing testwhere
```

---
## Reverse
|||
|-|-|
|**Summary**|Reverse a string|
|**Returns**|Reversed string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Input|

### Example
**Context**
``` json
{
    "value": "Some String WITH lots of UPPERCASE letters."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringReverse value}}
{{StringReverse "SOMETHING"}}
```
**Returns**
``` html
<strong>result:</strong>
.srettel ESACREPPU fo stol HTIW gnirtS emoS
GNIHTEMOS
```

---
## Titlecase
|||
|-|-|
|**Summary**|Convert string to titlecase|
|**Returns**|Titlecase string|
|**Remarks**||
|||
|**Parameters**||
|_str_|input|

### Example
**Context**
``` json
{
    "value": "Some String WITH lots of UPPERCASE letters."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringTitlecase value}}
{{StringTitlecase "SOMETHING"}}
```
**Returns**
``` html
<strong>result:</strong>
Some String With Lots Of Uppercase Letters.
Something
```

---
## Trim
|||
|-|-|
|**Summary**|Trim whitespace from left and right side of string|
|**Returns**|Trimmed string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|

### Example
**Context**
``` json
{
    "value": "      Some String WITH lots of UPPERCASE letters.      "
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringTrim value}}
{{StringTrim "      SOMETHING      "}}
```
**Returns**
``` html
<strong>result:</strong>
Some String WITH lots of UPPERCASE letters.
SOMETHING
```

---
## TrimLeft
|||
|-|-|
|**Summary**|Trim whitespace from left side of string|
|**Returns**|Trimmed string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|

### Example
**Context**
``` json
{
    "value": "      Some String WITH lots of UPPERCASE letters.      "
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringTrimLeft value}}
{{StringTrimLeft "      SOMETHING      "}}
```
**Returns**
``` html
<strong>result:</strong>
Some String WITH lots of UPPERCASE letters.      
SOMETHING      
```

---
## TrimRight
|||
|-|-|
|**Summary**|Trim whitespace from right side of string|
|**Returns**|Trimmed string|
|**Remarks**||
|||
|**Parameters**||
|_str_|Base string|

### Example
**Context**
``` json
{
    "value": "      Some String WITH lots of UPPERCASE letters.      "
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringTrimRight value}}
{{StringTrimRight "      SOMETHING      "}}
```
**Returns**
``` html
<strong>result:</strong>
      Some String WITH lots of UPPERCASE letters.
      SOMETHING
```

---
## Truncate
|||
|-|-|
|**Summary**|Truncate a long string|
|**Returns**|Truncated string|
|**Remarks**||
|||
|**Parameters**||
|_str_|String to truncate|
|_limit_|Max number of characters in final string|

### Example
**Context**
``` json
{
    "value": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia urna lectus."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringTruncate value 10}}
{{StringTruncate "something" 5}}
```
**Returns**
``` html
<strong>result:</strong>
Lorem ipsu
somet
```

---
## TruncateWords
|||
|-|-|
|**Summary**|Truncate a long string and base truncation on the number of words instead of characters and append a suffix(if set)|
|**Returns**|Truncated string|
|**Remarks**||
|||
|**Parameters**||
|_str_|String to trucate|
|_limit_|Number of words in final string(excluding suffix)|
|_suffix_|Suffix to append if string gets trucated|

### Example
**Context**
``` json
{
    "value": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia urna lectus."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{StringTruncateWords value 10}}
{{StringTruncateWords value 10 "..."}}
{{StringTruncateWords "something wicked this way comes" 2}}
{{StringTruncateWords "something wicked this way comes" 2 "test"}}
```
**Returns**
``` html
<strong>result:</strong>
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia...
something wicked
something wickedtest
```

---
## Uppercase
|||
|-|-|
|**Summary**|Convert string to uppercase|
|**Returns**|Uppercase string|
|**Remarks**||
|||
|**Parameters**||
|_str_|input|

### Example
**Context**
``` json
{
    "value": "Some String WITH lots of lowercase letters."
}
```
**Usage**
``` handlebars
<strong>result:</strong>
{{String.Uppercase value}}
{{String.Uppercase "something"}}
```
**Returns**
``` html
<strong>result:</strong>
SOME STRING WITH LOTS OF LOWERCASE LETTERS.
SOMETHING
```







---
## Format
|||
|-|-|
|**Summary**|Format a DateTime as a string|
|**Returns**|string|
|**Remarks**||
|||
|**Parameters**||
|_format_|The DateTime format to use |

### Example
**Context**
``` c#
var model = new 
{
  x = DateTime.Now
};
```
**Usage**
``` handlebars
<strong>result:</strong>
{{Format x \"yyyy-MMM-dd\"}}
{{Format (Now) \"yyyy-MMM-dd\"}}
```
**Returns**
``` html
<strong>result:</strong>
2020-Jan-27
2020-Jan-27
```