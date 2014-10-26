SUPRO is an Application Platform for client-server use, it's not a heavily loaded API service.

Thus `uncaughtException` stuff is collected, logged. If `wes` is used then '**uncaught@global**' is transferred into UI. Developer's roles (as of now `developer.local`, `admin.local`) will get alert on that to check and to decide what to do.
 
backend global functiton: `pushUncaughtException()`

frontend checks: `App.backend.req('/uncaughtExceptions')`

https://github.com/suprojs/supro/commit/e0167c6e5aa1d28bd15be157ce3015267ca0ff38
https://github.com/suprojs/supro/commit/38bccb3456203c586c9ff2ff090c4096c218f7a9

