This table stores data about files.

- Files may be stored on a S3 service
- Files may have owners


# Database Table

Field             | Type          | Description
------------------|---------------|----------------------------
idfile            | int AUTO      | Internal Id of the file
guid              | varchar(50)   | GUID of the file
iduser            | int           | Id of the user who uploaded the file
idowner           | int           | Id of the object who owns the file
idparent          | int           | Id of the parent file of this file
owner             | varchar(50)   | Class name of object who owns the file
name              | varchar(128)  | Logical name of the file (*i.e. image.png*)
size              | int           | Size of the file in bytes
bucket            | varchar(30)   | Name of the S3 bucket of the file (If in S3)
path              | varchar(128)  | Physical name of the file
uploaded          | datetime      | Date when file was first uploaded
description       | varchar(200)  | Description of the file
key               | varchar(50)   | Key data of the file
width             | int           | If image, width in pixels
height            | int           | If image, height in pixels

# PHP Record

   | Method                                      | Returns       | Description
---|---------------------------------------------|---------------|----------------------------
S  | [generateGUID()](#generateguid)             | string        | Generates a file GUID
S  | [byGuids($guids)](#byguidsguids)            | File[]        | Gets files by specified GUIDs
S  | [byOwners($names, $ids)](#byownersnamesids) | File[]        | Gets files by owners data
S  | [byOwner($name, $id)](#byownernameid)       | File[]        | Gets files by owner data
S  | [byRecords($records)](#byrecordsrecords)    | File[]        | Gets files of specified records
S  | [byRecord($record)](#byrecordrecord)        | File[]        | Gets files of specified record
   | [canIEdit()](#caniedit)                     | boolean       | Indicates if logged user may edit file
   | [deleteChildren()](#deletechildren)         | void          | Deletes the children definetly
   | [getOwner()](#getowner)                     | DataRecord    | Gets the owner of the file
   | [getOwnerPage()](#getownerpage)             | Page          | Gets the owner page (if any)
   | [getPhysicalPath()](#getphysicalpath)       | string        | Gets the physical path of file (If no S3)
   | [getS3()](#gets3)                           | S3            | Gets the S3 object
   | [getUrl()](#geturl)                         | string        | Gets the download URL of file
   | [isOnS3()](#isons3)                         | boolean       | Indicates if file is in S3
   | [physicalRemove()](#physicalRemove)         | void          | Removes physical file (If no S3)
   | [sendToPhysicalTrash()](#sendtophysicaltrash)| void         | Sends physical file to trash

# TypeScript Record

   | Member                                      | Returns       | Description
---|---------------------------------------------|---------------|----------------------------
S  | [extensionOf(name)](#extensionOfname)       | string        | Gets the extension of passed name
S  | [isImageExtension(e)](#isImageExtensione)   | boolean       | Indicates if the extension is of image
S  | [humanSizeOf(size)](#humansizeofsize)       | number        | Gets the human size of specified bytes
   | [createThumbChild()](#createThumbChild)     | void          | Creates a thumb of the file (If image)
   | [getChildByKey(key)](#getChildByKeykey)     | File          | Gets the child of passed key
F  | [children](#children)                       | File[]        | Children of the file
P  | [extension](#extension)                     | string        | Gets the extension of file
P  | [humanSize](#humansize)                     | string        | Gets the human size of bytes
P  | [isImage](#isimage)                         | boolean       | Indicates if the file is an image
P  | [url](#url)                                 | string        | Gets the download URL
