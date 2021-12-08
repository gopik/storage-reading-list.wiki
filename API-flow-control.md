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

# System capacity parameters

Since the system doesn't perform well when utilized near it's capacity limits, it's important to manage it's usage properly. First step is to understand
the system capacity. This is defined as maximum load the system can take such that response time stays within some maximum limit. For example, if we consider the system response time as the index lag and limit it to be under 30s, then the capacity of the system would be maximum upload rate (in requests per second or megabytes per second) such that all uploads are indexed within 30s of they getting success response from the system.

## Rate limits
This defines an API limit beyond which system becomes unresponsive. Then a usual approach is to keep the combined request rate across all clients within this limit. To ensure fairness, rate limits could be capped per client (via auth token or api key etc) but that's secondary detail.

## Concurrency limits
An alternative approach is to define the system capacity in terms of maximum concurrent requests that can make progress. If there are requests in flight equal to maximum concurrency of the system and more requests arrive, they are enqueued and kept waiting until one of the inflight request finishes. This adds to the latency of the request. What this implies is, beyond the maximum concurrency, requests spend useless time waiting in queue.

## Throughput
A closely related metric to request rate is throughput. This is the rate of work finished in the system. This is not same as request rate though. Request
rate is the rate at which requests enter the system and throughput is the rate at which requests finished. They are same as long as the number of
in flight requests is less than system concurrency. So in a way this is a property of the system where as request rate is external stimulus to the system.

# Little's Law
[Little's law](https://en.wikipedia.org/wiki/Little%27s_law#Finding_response_time) shows the relationship between system response time, throughput and concurrency. According to little's law:

```math
InflightRequestCount = AverageResponseTime * AverageThroughput
```

While the pending requests are less than maximum concurrency of the system, average response time is not impacted by request rate and throughput remains same as request rate. Once maximum concurrency is reached, throughput rate remains clamped and average response time increases as request rate increases.

# System Model

This is how a simplified model of our system will look like. Basically it is represented by a queue where requests land, and a set of resources with count same as maximum concurrency of the system. Whenever a resource is free, it takes an item from the queue and occupies the resource for entire duration of the request. It doesn't matter if request is synchronous or asynchronous, but until system's response contains the effect of the request, this resource is assumed to be occupied.

<img src="https://raw.githubusercontent.com/gopik/storage-reading-list/main/SystemModel.drawio.svg"/>

This is explained in a much clearer way in the netflix [blog](https://netflixtechblog.medium.com/performance-under-load-3e6fa9a60581) on concurrency limiting. The way we would model our image upload system is, when an upload request comes, it's added to the queue. Some request is picked up from queue and a resource is occupied till the image uploaded by this request is visible in search or some gallery etc. Once it is indexed, the resource is released.

Note it doesn't matter that upload api call itself will write the data somewhere and return a success code. But from the bigger system's perspective, it's still not complete.

Now it's clear that the requests sitting in the queue are not useful. They add to the response time and are committed from the caller's perspective.
The 2nd point is very important, say the request is in queue and system is busy. If the request now times out, the client doesn't know that it was
never seen by the system and is safe to be retried. Instead, if this request waited in client's queue, the state of the request is clear. Hence it's
important to avoid queued state (on the input side) where possible.

# Adaptive Limiting

# References
* https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/adaptive_concurrency_filter
* https://netflixtechblog.medium.com/performance-under-load-3e6fa9a60581
