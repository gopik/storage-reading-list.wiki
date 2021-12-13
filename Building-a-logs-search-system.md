# Logs management

Let's say we maintain a service which generates useful logs to help us understand how it functions. Going through the logs, we can find out what happened when something went wrong.
But managing this logs is not easy in a production system with 100s of services with many replicas that are handling 1000s of requests every minute. The amount of logs generated is huge and will fill up disk space quickly.
To avoid the disks getting filled up, log rotation is set which makes it easy to keep creating logs in new files and discard old logs regularly before disk runs out of space. If the logs need to be deleted quickly to keep up, we will lose information if we needed those logs to debug something. So a standard approach is to ship logs out to a cheaper storage system instead of deleting them. If needed, the logs can be fetched from this system.

# Logs search
Once we have the logs available, it is now possible to find the information needed. But this process is extremely slow. Without indexed logs, a large amount of time is spent in fetching the logs, grepping through them (potentially multiple times), writing scripts for further analysis etc. What we really need is a powerful analytics system which can answer structured queries from pot




# References
* https://dzone.com/articles/understanding-how-parquet - Parquet integration with other formats.
