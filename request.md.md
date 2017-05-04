# Request (PU)

Request is the function that create a closure function. The child function call a separated child_processes, wait for the child to answer an stdout (or stderr). After that we parse this string with the method PDS.parse.

## Interface
```js
interface IRequest {
    path: string, // Default: 'hub'
    callback: string, // Default: '_status'
    timeout: number, // Default: 10,000ms (10secs)
    debug: boolean, // Default: false
    maxBuffer: number,
    args: Array || PDS,
    encoding: string // Default: utf8
}
```

Path represent the Nimbus ADDR, args is the array of arguments (you have to put all arguments like for pu.exe). If you have to put two arguments with one empty just do thing like that : 

```js
var args = ["robotname",nodeuim.NOARGS];
// OR
var args = new nodeuim.PDS("robotname",void 0);
```

# Examples

```js
const Options = {
    callback: 'gethubs',
    timeout: 1500, 
}

const getHubs = Nimsoft.Request(Options);
getHubs()
.then( PDS => {
    const hubsArr = PDS.get('hubslist'); 
    hubsArr.forEach( hub => {
        logger.info(hub.name);
    }); 
})
.catch( err => logger.info(err) );
```

If you have parameter to send just add the argument `args` with an array or a PDS object.

Example with getrobots callback : 

```js
const Options = {
    callback: 'getrobots',
    timeout: 1500, // Millisecond
}

const getRobots = Nimsoft.Request(Options);
getRobots({ args: new PDS(void 0,void 0) })
.then( PDS => {
    const robotsArr = PDS.get('robotlist'); 
    robotsArr .forEach( robot => {
        logger.info(robot.name);
    }); 
})
.catch( err => logger.info(err) );
```

You can write the same with PDS : 

`{ args : new Nimsoft.PDS('robotname') }`
