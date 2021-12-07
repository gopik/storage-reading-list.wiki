# What is API flow control
A mechanism that we would like to use to maintain an optimal rate with which we call APIs. Usually this is done by configuring rate limits.
Consider an image upload service that provides an API to authenticated clients to upload images and makes them available for view/download/search.
This functionality has different performance limits, like

1. Uploads per second
2. Megabytes per second

as well as variability in response like -

1. index lag (item available for search after upload)
2. View lag (which depends on index for example)

