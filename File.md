This table stores data about files.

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