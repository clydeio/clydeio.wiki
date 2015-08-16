## Creating custom filters

Create new filters is extremely simple (and more if you are a NodeJS developer with some experience using *connect* or *express*).

A filter requires to create a module that exports an `init(name , config)` method responsible to return a middleware function:

```javascript
/**
 + My custom filter.
 +
 + @param  {String} id Identifier of the filter
 + @param  {Object} config JavaScript object with filter configuration
 + @returns {middleware} Middleware function implementing the filter.
 */
module.exports.init = function(id, config) {
    return function(req, res, next) {
        // Do whatever. I'm a filter !!!
    };
};
```

The `init()` method receives the `name` of the filter we have used in the configuration and the `configuration` options we have specified. It is up to you do whatever with the filter configuration and middleware.
