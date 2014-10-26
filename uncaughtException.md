SUPRO is an Application Platform for client-server use, it's not a heavily loaded API service.

Thus `uncaughtException` stuff is collected, logged. If `wes` is used then '**uncaught@global**' is transferred into UI. Developer's roles (as of now `developer.local`, `admin.local`) will get alert on that to check and to decide what to do.
 
backend global functiton: `pushUncaughtException()`

frontend checks: `App.backend.req('/uncaughtExceptions')`

https://github.com/suprojs/supro/commit/e0167c6e5aa1d28bd15be157ce3015267ca0ff38
https://github.com/suprojs/supro/commit/38bccb3456203c586c9ff2ff090c4096c218f7a9

Example using `module.pingback`.

`next()` gets to the normal error handling middleware which calls `res.end()`. Then `res.json()` in same chain will push data into `uncaughtException` because `res` already ended:
```js
App.backend.JS("next(new Error('= oops')) ; ret.async = true; return res.json('= more json')")
```
![image](https://cloud.githubusercontent.com/assets/243627/4781890/eb5740d6-5cc7-11e4-9534-1b4ae69c287e.png)

![image](https://cloud.githubusercontent.com/assets/243627/4781891/0e97bc74-5cc8-11e4-9863-976a057b74aa.png)

![image](https://cloud.githubusercontent.com/assets/243627/4781892/150c5e8e-5cc8-11e4-8ad7-ea85ab248448.png)


Example addition of a `can` in RBAC for event:
https://github.com/suprojs/supro/commit/401256f9677a0a0d9938e9a9be14b368456f6764
