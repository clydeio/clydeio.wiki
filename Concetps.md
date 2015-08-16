
## Concepts

Let's go to describe briefly the set of buzzwords related to Clyde:

- [Provider (or Private API)](#provider-or-private-api)
- [Public API](#public-api)
- [Consumer](#consumer)
- [Filter](#filter)

### Provider (or Private API)

By *provider* or *private API* we mean a well implemented API which is not ready to be wide open publicly.

For example, a company can have an API implementing its business operations but lacks from authentication, logging, rate limiting, etc.

### Public API

A public API is a wide open accessible API.

Clyde acts as a public API gateway receiving requests and redirecting to the corresponding provider (private API).

### Consumer

A consumer is any client who access resources from an exposed provider, that is, that consumes an API.

### Filter

Filters are a piece of software executed before and/or after a request is redirected to a provider and that can modify the `request` and `response` objects

> Note, a filter is nothing more than a *middleware* function. Clyde core and also many of its filters are implemented using the [connect](https://github.com/senchalabs/connect) project, so the concept of middleware is inherited from it.

Filters can be classified depending on the moment Clyde executes them, that is, before (*pre*) or after (*post*) request is proxied to the provider:

* **prefilters**: Those filters designed to be executed before Clyde proxies the request to the provider (the private API) and allow to manipulate the request: checking headers, changing query parameters, log request, etc.

* **postfilters**: Filters designed to be executed after Clyde proxies the request to the provider (the private API) and allow to manipulate the response: adding headers, removing data, etc.

Clyde gives flexibility enough to configure filter to be executed globally, per provider or per provider's resource. We can classify them as:

* **global pre/postfilter**: filters applied outside the so called *providers configuration zone* and affect any request.

* **provider pre/postfilter**: filters applied inside the so called *providers configuratin zone* and only affect those request on a given provider.

* **resource pre/postfilter**: filters applied on a given provider's resource, in the way, they only affect those requests addressed to a given resource of a provider.