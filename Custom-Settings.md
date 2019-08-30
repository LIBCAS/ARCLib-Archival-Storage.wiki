### Configuration through application.yml

Configuration of the Archival Storage is done through the *src/main/resources/application.yml* file. Here is a short description of some entries.

**security.jwt.secret** base64 encoded key used to sign the token  
**security.jwt.expiration** validity of the JWT token in seconds  
**spring.datasource** database configuration  
**spring.servlet.multipart.location** directory used by spring as temporary storage for uploaded files  
**spring.mail** mail server configuration  
**mail** mail content configuration  
**env** use *staging* to refresh the database with initial test data

**arcstorage.tmp-folder** workspace folder path  
**arcstorage.auth-key** path to .ppk file with private key used for authorization against remote logical storage  
**arcstorage.thread-count** number of threads used for asynchronous store request, i.e. those sent by the Ingest  
**arcstorage.reserved-thread-count** number of threads used for synchronous store request, used e.g. when updating ARCLib XML through the GUI editor  
**arcstorage.connection-timeout** timeout for connection to remote logical storage

### Runtime configuration through configuration object

Runtime configuration is done by user with role ADMIN by *system-administration-api*. The configuration allows to change:  
* *minStorageCount* (minimal number of attached logical storages)
* *readOnly* (readonly mode)