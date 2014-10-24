#### Wait events from backend: wes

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
    store = Ext.create(Ext.data.ArrayStore,{
        storeId: 'lftpd',
        listeners:{
            wes4store: function (json){  }
        }
    })
```
backend:
```js
    api.wes.broadcast('wes4store',{ store:'lftpd', data:[1,2,3]})
```
https://github.com/suprojs/supro/commit/865307f316fdb795055da79b81ab34e062f174f0

