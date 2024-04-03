# server.js
Server that connects to and interacts with KITE's CloudSQL database and storage bucket.

## Connections
To connect to the MySQL database, constants are created from user information stored in the server environment variables.

To add and remove files from the storage bucket, a GCP service account is used.

## functions
There are five functions in `server.js`

`sqlCommand` : generates SQL command to insert given data.

`create_6dCode` : generates a code using uuidv4. The last 6 digits of generated code are returned.

`downloadFile` : downloads a file from the GCP bucket into memory.

`deleteFile` : deletes a file from the GCP bucket

`uploadFile` : uploads a file into the GCP bucket

## pages
There are five pages in `server.js`

`/query` : returns all lines of data in CloudSQL database.

`/updateFile` : decrements the remaining number of downloads and deletes the proper rows in the database.

`/deleteFile` : deletes a file from the GCP bucket

`/uploadFile` : adds line into CloudSQL database from given array of data.

`/${hash}` : uses a 6-digit code in the URL to query that line in the database.