Example check for `'App.backend.JS'` on backend:
```js
// backend middleware
    function mwPingBack(req, res, next){
    var ret = { success: false }

        if(req.session && req.session.can && req.session.can['App.backend.JS']){
            ret.success = true
        } else {
            res.statusCode = 401
        }
        return res.json(ret)
    })
```
If there is no permission to access UI class/component e.g. `App.um.wes` then backend sends such dummy to be visually empty placeholder in any UI without need of more code boilerplate. Special cases must be handled manually.

**Request URL**: `http://localhost:3007/um/wes.js?_dc=1412089090996`
```js
if(window.Ext){
    console.warn("Unauthorized: App.um.wes")
    Ext.ns("App.um.wes")
    App.um.wes = Ext.Component
}

// instead of:
App.um.wes = (
function create_backend_wait_events(conn){
var defaults
    /* channel#2: receive events from backend, send user status */
        return 'something'
    }
})(Ext.create(App.backend.Connection))
```

Mutual check of `'App.view.Window->tools.refresh'` on both sides:
```js
// backend middleware
// file: app_modules/userman/lib/chat.js
    function mwChat(req, res, next){
    var ret = { success: false, data: null }//                               \..../
    var m = req.url.slice(1, 5)// call from UI: App.backend.req('/um/lib/chat/deve')

        if(!req.session || (
           'deve' === m && !req.session.can['App.view.Window->tools.refresh'])
        ){
            res.statusCode = 401// no auth
            return res.json(ret)
        }
    }
// frontend UI/ExtJS MVC
// file: userman/controller/Chat.js
function(override){
var id = 'App.um.controller.Chat'
   ,cfg = {
    extend: Ext.app.Controller,
    __name: id,
    models:[
        'App.um.model.chatUser'
    ],
    views:[
        'App.um.view.Chat'
    ],
    //chat: null,// dev tools: App.getApplication().getController('Chat').chat
    init: function controllerChatInit(){
    var me = this
       ,chat = new App.um.view.Chat

        chat.on({
            destroy: destroyChat
        })
        //more stuff
        return

        function destroyChat(){
            Ext.StoreManager.lookup('sid').destroyStore()

            me.application.eventbus.unlisten(me.id)
            me.application.controllers.removeAtKey(me.id)
            App.User.can['App.view.Window->tools.refresh'] && (
                App.backend.req('/um/lib/chat/deve')// reload backend api
            )
        }
    }
```
After https://github.com/olecom/enjsms/commit/2f2057a6b841c15470448733ea98a29d06f1e0b9 RBAC information can be seen in UI:
![image](https://cloud.githubusercontent.com/assets/243627/4465451/b7d16fa2-48db-11e4-9e49-54163dd0c822.png)

![image](https://cloud.githubusercontent.com/assets/243627/4465474/ee4fbd2c-48db-11e4-8aca-139319592b15.png)

Example of an authenticated user with compiled authorization info:

![image](https://cloud.githubusercontent.com/assets/243627/4552333/d7261ba4-4e81-11e4-9eaa-f37062e4bf31.png)
