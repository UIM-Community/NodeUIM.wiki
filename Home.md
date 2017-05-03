# NodeUIM API 

# Request

```js
interface IRequest {
    path: string,
    callback: string,
    timeout: number,
    debug: boolean,
    maxBuffer: number,
    encoding: string
}
```

Example (gethubs callback) : 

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
.catch( err => {
    logger.info(err.message);
});
```

If you have parameter to send just add the argument `args` with an array or a PDS object.

Example with getrobots callback : 

```js
const Options = {
    callback: 'getrobots',
    timeout: 1500, // Millisecond
}

const getRobots = Nimsoft.Request(Options);
getRobots({ args: ['robotname'] })
.then( PDS => {
    const robotsArr = PDS.get('robotlist'); 
    robotsArr .forEach( robot => {
        logger.info(robot.name);
    }); 
})
.catch( err => {
    logger.info(err.message);
});
```

You can write the same with PDS : 

`{ args : new Nimsoft.PDS('robotname') }`