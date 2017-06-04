The page configuration determines its behavior and its children. It is specified on the *Configuration Tab* when you select the page in the page explorer.

- [Configuring Pages](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration#configuring-pages)
- [Configuration Specification](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration#configuration-specification)
- [Fragments](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration#fragments)
- [Settings](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration#settings)
- [Children](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration#children)
- [Example](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration#example)

### JSON Format
The configuration of the page is stored in JSON format. Notice that this format requires that the format complies with the [JSON standard](http://www.json.org/), which often confuses programmers who omit some required characters.

# Configuration Specification
The configuration of pages is given in JSON format.

|Value|Type|Default Value|Description|
|---|---|---|---|
|fragments|`Fragments`|(Default fragments)| Fragments of specified page|
|children|`Children`|(Default children)|Specification for children of page|
|settings|`Settings`|(empty)|Settings for the page (Additional to specified by parent)|

# Fragments
Fragments are units of HTML that composes different parts of a page.

**Note**: Fragments should be expressed as an array. When expressed as an object, because in JavaScript objects are unsorted dictionaries, you may have unpredictable order of fragments in the page editor.

➡️ Specific Fragments are covered in detail in [Built In Fragments](https://github.com/menendezpoo/Fragment/wiki/Built-In-Fragments)

**Default Fragment**<br>
By default, when no `fragments` property is specified, a single `html` fragment named `body` is used for the page.

```json
[
  {
    "key": "body",
    "name": "strings.body"
  }
]
```
# Settings
Settings are values asked to the author of the page. 

This is useful for customizing the pages with values that are specific to the application of the page. You may define as many settings for the page as you want. 

|Value|Type|Default Value|Description|
|---|---|---|---|
|name|`string`|(empty)|Name of setting. May be a `strings` value.|
|type|`string`|`string`|Type of setting: `string`, `boolean`, `number` or `enumeration`|
|options|`array`, `object`|`undefined`|Options when type is `enumeration`|
|required|`boolean`|`false`|Tells if the setting is required


# Children
Children refers to the pages that belong to the page. Websites have a tree-like structure, where the name child is applied to the nodes that follow a particular node.

|Value|Type|Default Value|Description|
|---|---|---|---|
|mayHaveChildren|`boolean`|`true`|Value to specify if children of page may have more children|
|template|`string`|(Inherits)|Name of the template to use|
|fragments|`Fragments`|`true`|Default fragments for children|
|permissions|`Permissions`|`inherit`|Default permissions for the children
|settings|`Settings`|(empty)|Settings for the children pages

### Default Children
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

# Example
The following configuration is for the articles section of a website that writes reviews about technology gadgets. 

```json
{
  "fragments": [
    {
      "key": "intro",
      "name": "Introduction",
      "type": "html"
    },
    {
      "key": "previews",
      "name": "Previews",
      "type": "listing"
    }
  ],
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
    "fragments": [
      {
        "key": "intro",
        "name": "Introduction",
        "type": "html"
      },
      {
        "key": "illustration",
        "name": "Illustration",
        "type": "image",
        "image-width": 1000,
        "image-height": 400      
      },
      {
        "key": "body",
        "name": "Article",
        "type": "html"
      }
    ]
  }
}
```