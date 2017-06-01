This settings are stored in the `Setting` table under the ownership:

- `owner`: `global`
- `idowner`: `0`

|Value|Type|Default Value|Description|
|---|---|---|---|
|analytics-account|`string`|(Empty String)| Google Analytics Account (UA-XXX)|
|home|`string`|(Empty String)| GUID or Id of home page
|theme|`string`|(Empty String)| Name of the theme to use
|title|`string`|(Empty String)| Title pattern|
|inline-js|`boolean`|`false`|Inlines and minimizes JavaScript
|inline-css|`boolean`|`false`|Inlines and minimizes CSS


### `title`
Used for page titles, in `sprintf` format, e.g.

- `"%s - The best source of information"`
- `"%s:  Gadgets, Phones and More"`

**Note**: `%s` Would be the Title of the Page.
