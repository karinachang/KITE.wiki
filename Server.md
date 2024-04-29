# server.js
Server that connects to and interacts with KITE's CloudSQL database and storage bucket.

## Connections
To connect to the MySQL database, constants are created from user information stored in the server environment variables.

To add and remove files from the storage bucket, a GCP service account is used with permissions to upload and download artifacts.

## functions
There are five functions in `server.js`

`sqlCommand` : generates SQL command to insert data (given as a JSON string) into the connected MySQL database.

`create_6dCode` : generates a code using uuidv4. The last 6 digits of generated code are returned.

`downloadFile` : downloads a file from the GCP storage bucket into memory.

`deleteFile` : deletes a given file from the GCP storage bucket

`uploadFile` : uploads a given file into the GCP storage bucket

## pages
There are six pages in `server.js`

`/query` : receives a 6-digit code from the frontend and returns the SQL query for that code.

`/downloadFile` : receives a 6-digit code from the front end and returns a link to the file associated with that code to be downloaded

`/getTotalSize` : receives 6-digit code from the front end and returns the total byte size of the file associated with it.

`/updateFile` : decrements the number of remaining downloads of a given code and deletes the row in the database linked to that code if the remaining number of downloads is <1 or the time of death has passed.

`/uploadFile` : adds line into CloudSQL database from given metadata and generated 6 digit code.

`/${hash}` : uses a 6-digit code in the URL to query that row in the database.