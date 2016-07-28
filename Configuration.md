Whilst [creating a new instance](Tutorial#create-a-redibox-instance) of RediBox, you're able to pass in custom configuration options as the first parameter.

```javascript
const RediBox = new RB({
  redis: {
    host: 'my-redis-host.com',
    port: 6380,
  },
});
```

## Defaults

The [default configuration](https://github.com/redibox/core/blob/master/src/defaults.js#L7) for RediBox:

### redis

* [scaleReads](https://github.com/luin/ioredis#read-write-splitting) (**all**, _slave_)
* [dropBufferSupport](https://github.com/luin/ioredis/wiki/Improve-Performance#dropbuffersupport-option) (**true**, _false_)
* keyPrefix ('rdb', _string_)
* connectionTimeout (6000, _integer|miliseconds_)
* host ('127.0.0.1', _string_)
* port (6379, _integer_)
* db (0, _integer_)

### pubsub

### log

### hooks
