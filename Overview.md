RediBox is a library which utilises the power of [Redis](http://redis.io) to bring PUBSUB subscription management to Node.JS. 

Under the hood, RediBox uses [ioredis](https://github.com/luin/ioredis) to communicate with Redis. 

## Features

RediBox offers out of the box support for clusters, sentinels and standalone Redis servers. It provide utilities for Redis client connection monitoring, scaling cluster reads with READONLY, advanced subscriptions via PUBSUB, lua script management and executing commands against a cluster.

It is also highly extensible via [Hooks](#).

## Prerequisites

- Node.JS version 6.*
- NPM 3.*
- Redis >=2.6.12

***

[_Tutorial_](Tutorial)