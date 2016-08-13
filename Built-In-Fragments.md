##Default Attributes
The following attributes apply for any kind of fragment:

|Value|Type|Default Value|Description|
|---|---|---|---|
|name|`string`|**Required**|Key for the fragment. Use *variable-style* name|
|key|`string`|**Required**|Name for the fragment for human use|
|type|`string`|`html`|Type of fragment. Used only in the editor|
|tag|`string`|`div`|Tag to use to render tag|
|custom|`object`|`{}`|Safe zone to include your own settings|

##HTML Fragment
Admits any HTML content

**Type**: `html`

##Image Gallery Fragment
A list of images, with additional data of its presentable image. 

When you add an image to the gallery, the original image is presented, though, a **thumbnail** and a **presentable** versions of the image are created.

**Type**: `gallery`

|Value|Type|Default Value|Description|
|---|---|---|---|
|image-fit|`string`|`aspect-fill`|`aspect-fit`,`aspect-fill`,`aspect-fill-far`,`aspect-fill-near`|
|image-width|`number`|`800`|Width of presentable image|
|image-height|`number`|`600`|Height of presentable image|
|print-images|`boolean`|`false`|If activated prints both the images and thumbnails|
|thumb-fit|`string`|`aspect-fit`|`aspect-fit`,`aspect-fill`,`aspect-fill-far`,`aspect-fill-near`|
|thumb-width|`number`|`200`|Width of thumbnail|
|thumb-height|`number`|`200`|Height of thumbnail|