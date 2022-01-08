# Components
* Client
  * Browser that connects to sql frontend
* SQL frontend
  * http api to run sql on tables provided by catalog
* Ballista scheduler and workers
* Catalog
  * Map the data into tables to be queried - Is it manually created, like pointing a table to blob path prefix?
* Data
  * Raw data pointed to by the catalog - Data is produced by existing systems.
