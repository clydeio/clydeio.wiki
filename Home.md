![](img/logo.png)
<img src="img/logo.png" alt="logo"/>

Clyde is an open source NodeJS based API gateway.

When developing an API the most important part resides on designing and implementing the business logic and operations. This is true but we know real life projects requires also many other things that can become defiant challenges: logging, authentication, rate limiting, etc.

Clyde allows to concentrate on the implementation of our API business logic, leaving the rest of work to Clyde.

> **Disclaimer !!!**
>
> Clyde is currently a proof of concept. It is unstable and in heavy development process to implement a first core version.
>
> ![Clyde the orangutan](http://www.wweek.com/portland/imgs/media.images/18764/movies_everywhich.widea.jpg)



## Introducing Clyde

> **Note:** Impressed by the [Kong](http://getkong.org/) project and by the need to protect a private API I started *Clyde* project. I choose Clyde name because it is, like Kong, the name of one of the most famous movie apes.

Clyde is an API gateway, which means it receives requests and redirects to the right API implementation meanwhile applies any number of so called *filter* before and/or after redirecting the request.

![Clyde](img/clyde.png)

The power of Clyde resides in the way it manages the filters, making it extremely modular and configurable.

In addition, Clyde filters are really easy to extend so anyone can implement its own filters to satisfy their needs.
