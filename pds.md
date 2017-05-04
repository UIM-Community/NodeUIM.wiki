# PDS

Little PDS wrapper (not really a PDS Object at all, just a higher interface).

Useful to pass arguments for Request method 

```js
{ args: new PDS(void 0,void 0) }
```

## API

#### parse(stdout: String) -> Map

take a stdout string and try to parse the whole str to a valid ES6 Map. Then the Map is returned.