The page configuration determines its behavior and its children.

##Configuration Specification
The configuration of pages is given in JSON format.

|Value|Type|Default Value|Description|
|---|---|---|---|
|fragments|`Fragments`|(Default fragments)| Fragments of specified page|
|children|`Children`|(Default children)|Specification for children of page|
|settings|`Settings`|(empty)|Settings for the page (Additional to specified by parent)|

##Configuration Example
The following configuration is for the articles section of a website that writes reviews about technology gadgets. 
```json
{
  "fragments": {
    "intro": {
      "name": "Introduction",
      "type": "html"
    },
    "previews": {
      "name": "Previews",
      "type": "listing"
    }
  },
  "children":{
    "mayHaveChildren": false,
    "settings": {
       "gadget-type":{
         "name": "Gadget Type",
         "type": "enumeration",
         "options": ["Smartphone", "Smartwatch", "Laptop"] 
       },
       "is-apple":{
         "name": "Is Apple",
         "type": "boolean"
       }
    },
    "fragments": {
      "intro": {
        "name": "Introduction",
        "type": "html"
      },
      "illustration": {
        "name": "Illustration",
        "type": "image",
        "width": 1000,
        "height": 400      
      },
      "body": {
        "name": "Article",
        "type": "html"
      }
    }
  }
}
```
##`Fragment` Specification
|Value|Type|Default Value|Description|
|---|---|---|---|
|key|`string`|Required|Name of fragment, *variable-style*|
|name|`string`|Required|Name of fragment. May be a `strings` value|
|type|`string`|`html`|Type of fragment: `html`, `image`, `gallery`, `video`, `youtube`|
|fit|`string`|`aspect-fill`|When type is `image`: `aspect-fit`, `aspect-fill` or `center`|
|width|`number`|`0`|When type is `image`, image width|
|height|`number`|`0`|When type is `image`, image height|
|thumb-fit|`string`|`aspect-fill`|When type is `gallery`: `aspect-fit`, `aspect-fill` or `center`|
|thumb-width|`number`|`0`|When type is `image`, image width|
|thumb-height|`number`|`0`|When type is `image`, image height|

###Default Fragments
By default, when no `fragments` property is specified, a single `html` fragment named `body` is used for the page.

```json
[
  {
    "key": "body",
    "name": "strings.body"
  }
]
```
##`Children` Specification
|Value|Type|Default Value|Description|
|---|---|---|---|
|mayHaveChildren|`boolean`|`true`|Value to specify if children of page may have more children|
|fragments|`Fragments`|`true`|Default fragments for children|
|permissions|`Permissions`|`inherit`|Default permissions for the children

###Default Children
```json
"children": {
  "mayHaveChildren": true
}
```

Example of `permissions` property:
```json
"children": {
  "permissions": {
    "owner": 59,
    "group": 27,
    "other": 0
  }
}
```

##`Settings` Specification
|Value|Type|Default Value|Description|
|---|---|---|---|
|name|`string`|(empty)|Name of setting. May be a `strings` value.|
|type|`string`|`string`|Type of setting: `string`, `boolean` or `enumeration`|
|options|`array`, `object`|`undefined`|Options when type is `enumeration`|