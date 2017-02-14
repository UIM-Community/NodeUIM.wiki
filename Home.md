# NodeUIM API 

# PU

```js
interfaces INimRequest {
    path: string; // default: hub
    callback: string; // default: _status
    timeout: number; // default: 5000 (5 secondes)
    debug: boolean; // default: false
    maxBuffer: number; // default: 3000kb
    encoding: string; // default: utf8
}
```

Example : 

```js
let Options = {
    callback: 'gethubs',
    maxBuffer: 1024 * 400, // 400KB
    timeout: 10000, // Millisecond
    encoding: 'utf8'
}
nimSDK.pu(Options).then( Response => {
    // Response.rc, Response.map 
}).catch( PUObject => {
    console.log(PUObject.error);
});