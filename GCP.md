Google Cloud Platform is used to host the database and backend. KITE utilizes Compute Engine to host the backend on a VM, a Cloud SQL database to store file information, and a storage bucket to store files.

# Compute Engine
* Name: backend
* Zone: us-central1-a
* Machine Type: e2-small
* Boot Disk: Linux Debian 12
* Storage: 10GB
* External IP: 35.224.194.155

Virtual Machine with Docker installed and a local repo of our GitHub in the home directory. `docker compose up` keeps the backend running on the VM, and the frontend communicates to it through the External IP address above. Our backend has JS code routing to our database and storage bucket.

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

A MySQL instance hosted and managed entirely in GCP to store user-unique codes, the location of their uploaded files in the storage bucket, and any upload settings and specifications related to their files.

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

The user database, `KITE`, has one table labeled `storage`. This table contains a file's generated hash code, time of death, the number of remaining downloads, an optional password, the name of the zip file as a string, the number of files in the zip file, and the total byte size of the zip file.

![image](https://github.com/karinachang/KITE/assets/146487590/a984353d-a869-46e3-9f2d-6accd0a60b11)


