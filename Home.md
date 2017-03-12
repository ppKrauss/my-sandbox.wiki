This project solves some usual API Gateway drawbacks. There are many ways to implement an *API Gateway* at server-side. Imagining only its functionality as a simple *router*, there are two ways: as a independent software package (like [npmjs.com/http-proxy](https://www.npmjs.com/package/http-proxy)) as an application (simple *script*)  of the  [web server](https://en.wikipedia.org/wiki/Web_server) (eg. Nginx or Apache), by its rewrite module for [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy). This project is an specialilized solution for Nginx,

![](https://github.com/ppKrauss/my-sandbox/raw/master/OpenAPI-Gateway-generator/assets/Reverse_proxy2.svg.png)

that use a reverse-proxy and implement it as an script. 


In this context the most usual drawbacks are:<sup>[1]</sup>

* It is yet another highly available component that must be developed, deployed, and managed. 
* a risk that the API Gateway becomes a development bottleneck &mdash; developers must update the API Gateway in order to expose each microservice’s endpoints... and developers will be forced to wait in line in order to update the gateway. 

## References

1. [nginx.com/blog](https://www.nginx.com/blog/building-microservices-using-an-api-gateway/), "Building Microservices: Using an API Gateway". 

2. [wikipedia.org](https://en.wikipedia.org/wiki/Composite_pattern), "Composite pattern". Definition.

3. [yosriady/api-development-tools](https://github.com/yosriady/api-development-tools#api-gateways), "HTTP API Development Tools/API Gateways". A list of interesting API Gateways.

4. [auth0.com/blog](https://auth0.com/blog/an-introduction-to-microservices-part-2-API-gateway/), "API Gateway - An Introduction to Microservices, Part 2 / What is an API gateway and why use it?".

Similar projects or product modules with similar function:
* https://tyk.io (see gateway building)
* https://github.com/ppKrauss/PostgREST-writeAPI
* https://github.com/antirez/redis
* https://github.com/twitter/twemproxy
* http://www.memcached.org/

To review
* ...
* https://auth0.com/blog/an-introduction-to-microservices-part-2-API-gateway/
* 
