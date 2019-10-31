The preferred mode for running Fragment is as a Docker container.

Use this command to run an instance on your machine:
```bash
# Run volatile container
docker run menendezpoo/fragment:latest \
       -e FRAGMENT_DATA_DRIVER=sqlite \
       -e FRAGMENT_ROOT_PASSWORD=root \ 
       -p 80:80  
```

## Persistence
Since container volumes are volatile, you can leverage docker volumes to
persis two important directories that preserve the state of the 
installation.

|Description|Path|
|---|---|
|SQLite database file folder|`data/`|
|File uploads folder|`html/fragment/files`|

The SQLite database folder is outside the public folder for security reasons
and the files folder is not.

So the same command above, but with volumes would look like:

```bash
# Run container with persisting volumes
docker run menendezpoo/fragment:latest \
       -e FRAGMENT_DATA_DRIVER=sqlite \
       -e FRAGMENT_ROOT_PASSWORD=root \ 
       -v data-fragment:/var/www/data \
       -v files-fragment:/var/www/html/fragment/files \
       -p 80:80  
```