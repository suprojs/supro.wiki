#### Wait events from backend: wes

Simple XHR-based long pulling (no socket.io or similar).

UI: [App.um.wes()](https://github.com/suprojs/supro/blob/master/app_modules/userman/wes.js)

Backend: [/um/lib/wes](https://github.com/suprojs/supro/blob/master/app_modules/userman/lib/wes.js)

Examples of usage in backend from chat in userman app_module:

List user sessions:
```js
function api_user(ret, api, l____, req, r__, n___){
    if('/user' == req.url.pathname && 'GET' == req.method){
        ret.data = api.wes.list_ids.call()
    }

    ret.success = true
}
```
https://github.com/suprojs/supro/blob/master/app_modules/userman/lib/chat_user.js


Send(broadcast) chat text:
```js
function append_log(){// limit is '4mb' in `app_main\lib\middleware\postTextPlain.js`
var msg = JSON.stringify(req.json) + '\n'

    api.wes.broadcast('chatmsg@um', msg)
    local.log_file.write('{"d":"' + d.toISOString() + '",' + msg.slice(1))
    ret.success = true
    res.json(ret)
}
```
https://github.com/suprojs/supro/blob/master/app_modules/userman/lib/chat_text.js

#### wes4store: server push / server side events for `Ext.data.store`
UI usage:
```js
    store = Ext.create(App.store.WES,{
        storeId: 'lftpd',
        listeners:{
            wes4store: function (json){  }
        }
    })
```
backend:
```js
    api.wes.broadcast('wes4store',{
        store: 'lftpd',
        data:[
            { id: 'DUMMY', sts: 'runs', txt: 'runs'},
            { id: 'NULL'}
        ]
    })
```
Development with `module.pingback`: run backend code from UI/console:

![image](https://cloud.githubusercontent.com/assets/243627/4781548/9d1008fa-5ca8-11e4-80ca-6314481f9da1.png)

https://github.com/suprojs/supro/commit/ff929d4168f94c116ba55aac2e664a13d35dd995

ui example: https://github.com/suprojs/suprolftpd/commit/a0a002d1e41c77ae92290d51ad52b7d0a7bf06e7

#### wes4store: events for `model.on('datachanged')`

implementation:
```diff
         wes4store: function(json){//{ store: 'storeId', data:[{model}, {model}]}
-        var view, data, model, j
+        var view, data, model, updated, j
 
             if(this.view){
                 if(!(view = this.view.view)){// is not grid with view
 @@ -186,9 +186,9 @@ Ext.define('App.store.WES',{
             if(Array.isArray(data = json.data)){
                 for(j = 0; j < data.length; ++j){
                     if((model = this.getById(data[j].id))){
-                        if(model.set(data[j])){
+                        if((updated = model.set(data[j]))){
                             // inform interested parties
-                            /*model.fireEventArgs('datachanged',[ model ])*/
+                            model.fireEventArgs('datachanged',[ model, updated ])
                             // if grid view available, highlight row
```
https://github.com/suprojs/supro/commit/20b60ebad63664285ec62e154dba9f7259ad51b4

Example of use. Append messages to logs if `model.on('datachanged')`:

https://github.com/suprojs/suprolftpd/commit/771694b315a7d3b7e9b4590ae54580c2c47af43f

Also such subevents (i.e. single data updates) can be queued by event multiplexing feature. It provide bunch of model updates by one 'wes4store'.

Implementation of cleanup of event multiplexor:
https://github.com/suprojs/supro/commit/e288ebeb2678d4554a2ee5c051cfb5b0b2d4f655

Example use:
https://github.com/suprojs/suprolftpd/commit/31d306aae6991d5b93b4d59560e6e853440d525f

##### Optimized cell/row updates without full re-rendering
Impementation:
https://github.com/suprojs/supro/commit/f90c8df8f9ffca07fcbaa5d347b9dbd77ab62337

Example use:
https://github.com/suprojs/suprolftpd/commit/2932c8e4b58c0db45242dde1eaaffdf63d80454b

#### REFERENCES
http://bannockburn.io/2013/06/realtime-grid-updates-with-extjs-nodejs-and-socket-io/

#### Forum
[How do I handle server push within ExtJS 4.2.2](http://www.sencha.com/forum/showthread.php?280767-How-do-I-handle-server-push-within-ExtJS-4.2.2-app&p=1072188&viewfull=1#post1072188)