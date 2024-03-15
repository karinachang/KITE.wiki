# server.js
Server that connects to the CloudSQL database and runs various queries to interact with it.
## functions
There are three functions in `server.js`

`downloadFile` : downloads a file from the GCP bucket into memory.

`create_uuid` : generates a code using uuidv4. The last 6 digits of generated code are returned.

`sqlCommand` : generates SQL command to insert given data.
## pages
There are five pages in `server.js`

`/query` : returns all lines of data in CloudSQL database.

`/update` : decrements the remaining number of downloads and deletes the proper rows in the database.

`/delete` : displays the rows that need to be deleted

`/uploadFile` : adds line into CloudSQL database from given array of data.

code page : uses a 6-digit code in the URL to query that line in the database.