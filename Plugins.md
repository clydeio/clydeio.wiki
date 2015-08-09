

## Check configuration

```javascript
// Check for configuration parameters
if (!config || !config.consumers || Object.keys(config.consumers).length === 0) {
  throw new Error("'simple-http-auth': Invalid filter parameters !!! At least one consumer must be specified");
}
if (!config.method) {
  throw new Error("'simple-http-auth': An authentication method must be specified !!!");
} else if (config.method !== "basic" && config.method !== "digest") {
  throw new Error("'simple-http-auth': Allowed authentication methods: 'basic' and 'digest'.");
}
```