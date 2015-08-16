Clyde is an open source NodeJS based API gateway.

When developing an API the most important part resides on designing and implementing the business logic and operations. This is true but we know real life projects requires also many other things that can become defiant challenges: logging, authentication, rate limiting, etc.

Clyde allows to concentrate on the implementation of our API business logic, leaving the rest of work to Clyde.

## What is a gateway?

A gateway is a single entry point responsible to receives requests and redirects to the right API implementation meanwhile applies any number of so called *filter* before and/or after redirecting the request. We can understand a gateway like a mix between a firewall and proxy. Note, [API gateways](http://microservices.io/patterns/apigateway.html) are also a pattern extensively used on microservices architectures.

![Clyde](img/clyde.png)

The power of Clyde resides in the way it manages the filters, making it extremely modular and configurable. In addition, Clyde filters are really easy to extend so anyone can implement its own filters to satisfy their needs and reusing the power of all the existent NodeJS packages.
