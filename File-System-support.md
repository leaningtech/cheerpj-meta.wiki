CheerpJ provides full filesystem support for converted Java applications. Read-only and Read-Write filesystems are exposed in Java and can be used as regular file systems.

# File Systems in CheerpJ

CheerpJ implements two main file system concepts:
1. A read-only, HTTP-based filesystem
2. A read/write, IndexedDB-based, persistent filesystem

CheerpJ filesystems are implemented as UNIX-style virtual filesystems with multiple mount points. Three default mount points are defined as follows:
1. /app/ -> An HTTP-based read-only filesystem, used to access JARs and data from your local server.
2. /files/ -> An IndexedDB-based, persistent read-write file system
3. /lt/ -> Another HTTP-based read-only filesystem, pointing to the CheerpJ runtime

# /app/ mount point
The /app/ mount point corresponds to a virtual read-only, HTTP-based filesystem. /app/ is used to access JAR files and data from your local server.

The /app/ directory is virtual, and only exists inside of CheerpJ. It is required to distinguish files from the local server from runtime files and files stored in the browser database. 

The /app/ directory refers to the root of your web server. So, assuming that your web server is available at http://127.0.0.1:8080/, here are some example file mappings:

/app/TextDemo.jar -> http://127.0.0.1:8080/TextDemo.jar
/app/subdirectory/data.txt -> http://127.0.0.1:8080/subdirectory/data.txt
