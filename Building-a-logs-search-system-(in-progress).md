# Logs management

Let's say we maintain a service which generates useful logs to help us understand how it functions. Going through the logs, we can find out what happened when something went wrong.
But managing this logs is not easy in a production system with 100s of services with many replicas that are handling 1000s of requests every minute. The amount of logs generated is huge and will fill up disk space quickly.
To avoid the disks getting filled up, log rotation is set which makes it easy to keep creating logs in new files and discard old logs regularly before disk runs out of space. If the logs need to be deleted quickly to keep up, we will lose information if we needed those logs to debug something. So a standard approach is to ship logs out to a cheaper storage system instead of deleting them. If needed, the logs can be fetched from this system.

# Search
Once we have the logs available, it is now possible to find the information needed. But this process is extremely slow. Without indexed logs, a large amount of time is spent in fetching the logs, grepping through them (potentially multiple times), writing scripts for further analysis etc. What we really need is a powerful analytics system which can answer structured queries from potentially unstructured data.

Ideally we would index these either in a database or a search engine. But logs search use case is different from either of these solutions. Database is
used for transactional operations where we make updates and make point queries. Usually transactional databases don't scale to analytic work loads. Search engine (and analytics databases) is used for complex queries where updates are not frequent. Logs workload is append only, so databases are not suitable. Search engine (ELK) or analytics db (bigquery) are more suitable for logs search. Their differences are mostly due to how they index the data.

# Lucene and Parquet
Search engines typically have a lucene type index which is a columnar index supporting various data types. This has very strong support for indexing
free form text data that enables powerful queries.

Analytics databases use columnar data store like parquet that is more suitable for structured data. The schema is similar to what we would put in a transactional database, but it's optimized for 



# References
* https://dzone.com/articles/understanding-how-parquet - Parquet integration with other formats.
