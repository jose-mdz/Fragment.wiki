This table stores data about fragments. Fragments are pieces of HTML code that compose pages content by itself.

# Database Table

Field             | Type          | Description
------------------|---------------|----------------------------
idfragment        | int AUTO      | Internal Id of the fragment
idpage            | int           | Id of the page of the fragment
name              | varchar(50)   | Fragment's key
value             | longtext      | Fragment HTML code




# PHP Record

   | Method                                      | Returns       | Description
---|---------------------------------------------|---------------|----------------------------
S  | [elementAttributes($html)](#elementAttributeshtml)| array   | Gets attributes of specified tag
S  | [findTagIn($tag, $haystack)](#findtagintaghaystack)| array  | Finds tag in html code
S  | [findTagsIn($tag, $haystack)](#findtagsintaghaystack)| array| Finds tags in html code
   | [getTagsByName($name)](#gettagsbynamename) | array          | Finds the tags in the fragment
   | [getImages()](#getimages)                  | array          | Finds the <img> tags in fragment
   | [getImagesSrc()](#getimagessrc)            | array          | Finds the src attribute of fragment images
   | [getFirstImage()](#getfirstimage)          | array          | Gets the first image of fragment
   | [getFirstImageSrc()](#getfirstimagesrc)    | array          | Gets the src of first image



# TypeScript Record

   | Member                                      | Returns       | Description
---|---------------------------------------------|---------------|----------------------------
   | none                                        |               | 
