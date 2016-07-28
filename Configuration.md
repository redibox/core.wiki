Whilst [creating a new instance](Tutorial#create-a-redibox-instance) of RediBox, you're able to pass in custom configuration options as the first parameter.

```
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

