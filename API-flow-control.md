# What is API flow control
A mechanism that we would like to use to maintain an optimal rate with which we call APIs. Usually this is done by configuring rate limits.
Consider an image upload service that provides an API to authenticated clients to upload images and makes them available for view/download/search.
This functionality has different performance limits, like

1. Uploads per second
2. Megabytes per second

as well as variability in response like -

1. Index lag (item available for search after upload)
2. View lag (which depends on index for example)

# System limits

Ideally we want very high upload rate and low response times but there are limits to a system which limits these. Beyond these limits, many of these these things occur -

1. Uploads start failing.
2. Uploads time out.
2. Lags increase to unacceptable ranges.

Hence it's important to restrict the service usage within system limits. Usual approach is to limit it conservatively and when system usage approaches the limit, we increase the resources available to the system. The resources that define the system limits are usually following (and more) -

1. Available network bandwidth (ingress/egress)
2. Storage bandwidth
3. CPU time
4. RAM
5. Other resources that limit concurrency (maximum number of active connections to db etc)

## Bottlenecks

Usually systems are bottlenecked by one of these resources and the system capacity is determined by the bottleneck resource. Increasing other resources would not improve system capacity if it's limited due to a bottleneck resource.

# Managing system usage

Since the system doesn't perform well when utilized near it's capacity limits, it's important to manage it's usage properly. First step is to understand
the system capacity. This is defined as maximum load the system can take such that response time stays within some maximum limit. For example, if we consider the system response time as the index lag and limit it to be under 30s, then the capacity of the system would be maximum upload rate (in requests per second or megabytes per second) such that all uploads are indexed within 30s of they getting success response from the system.

## Rate limits
This defines an API limit beyond which system becomes unresponsive. Then a usual approach is to keep the combined request rate across all clients within this limit.