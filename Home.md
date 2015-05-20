Welcome to the clyde wiki!

## History

Based on [Kong](http://getkong.org/) and the requirement to protect a private API I started Clyde.
I choose Clyde name because it is, like Kong, the name of one of the most famous movie ape.

## Goals

A mediator between client and a private API. Clyde really receives the request, applies some filters (plugins), makes the resultant request to the private API and returns data to the client again.

* HMAC security.
* API KEY security.
* Rate limit.
* Query transformation.
* Monitoring.