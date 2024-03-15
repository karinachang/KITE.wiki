Google Cloud Platform is used to host the database and backend. A user makes requests to a Cloud Functions backend through the web or mobile KITE applications. Cloud Functions then stores or retrieves data in the Cloud SQL database to serve the client.

# Bucket (File Storage)

The bucket is used as a storage location for files uploaded by clients.

* Name: kitebucket
* GCP automatically encrypts the files
* Globally unique
* Accessible in all US regions
* 5 TB of storage
* Not publicly accessible by the Internet
* Uniform IAM permissions (all files in the bucket have the same user authentication requirements to be accessed)
* Only accessible internally by database queries

# Cloud SQL (Database)

A MySQL instance hosted and managed entirely in GCP to store user-generated codes and their related files as well as any upload settings and specifications.

* Name: kitedb
* Hosted on a VM (Compute Engine in GCP) with a single core processor, 3.75 GB RAM, and a 10GB SSD, non-scaling
* Publicly accessible by HTTPS
* Automatically encrypted by GCP
* Hosted in us-central1 region, single zone
* Costs .07 per hour, or .68 per day.
* MySQL 8.0

<img src="https://github.com/karinachang/KITE/assets/80844614/0100cce0-8426-4871-b5c3-3478c83d8914" width="400"/>

Within the kitedb instance, there are five data bases. The databases `information_schema`, `mysql`, `performance_schema`, and `sys` are all auto-generated.

<img src="https://github.com/karinachang/KITE/assets/80844595/c7d2c2f2-4710-45c8-b361-231280df0b1b" width="600"/>

The user database, `KITE`, has one table labeled `storage`. This table contains automatically hashed text, time of death, the number of current downloads, maximum downloads, an optional password, and a storage address stored as a string. 

<img src="https://github.com/karinachang/KITE/assets/80844595/b4cbe972-7e5b-4c08-9aab-532275bc1762"/>