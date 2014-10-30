#### request: Checking if  is in JSON content-type:

```js

    if(req.json){
    // handle json data
    }
```
https://github.com/suprojs/supro/commit/d868c5bb0016805c52b64d36b06c0ef1fd312134

#### response: callback and EventEmitter styles

Normal path of any request is as:

```js
    var ret = { success: true, data: null}
    ...
    ret.data = { info: 'info' }
    ...
    return res.json(ret)
```

If there are errors in callbacks, they are handled as

```js
    function callback(err, data){
        if(err) return next(err)

        ret.data = data
        return res.json(ret)
    }
```

If error were sent via EventEmitters, then `res` is done. Any subsequent use of `res.json()` in same request/response handling chain will put data into `pushUncaughtException(ret)` which will store it (and if `wes` is there, will fire '**uncaught@global**' event for UI)

```js
    stream.on('error', function(err){
        next(err)// fired
    })
    ret.data = data

    return res.json(ret) // -> pushUncaughtException(ret)
```
https://github.com/suprojs/supro/commit/3149a9c5ff9e170bc054404aa34e80c3c36d3eb7

Example using `module.pingback`:
```js
App.backend.JS("next(new Error('= oops')) ; ret.async = true; return res.json('= more json')")
```
![image](https://cloud.githubusercontent.com/assets/243627/4781890/eb5740d6-5cc7-11e4-9534-1b4ae69c287e.png)

![image](https://cloud.githubusercontent.com/assets/243627/4781891/0e97bc74-5cc8-11e4-9863-976a057b74aa.png)

![image](https://cloud.githubusercontent.com/assets/243627/4781892/150c5e8e-5cc8-11e4-8ad7-ea85ab248448.png)
