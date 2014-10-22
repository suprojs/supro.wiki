##UI:
```js
Ext.globalEvents.fireEvent('updateVersions')
Ext.globalEvents.fireEvent('createViewport')
Ext.globalEvents.fireEventArgs('usts@UI',...)
Ext.globalEvents.fireEventArgs('logout',...)
Ext.globalEvents.fireEventArgs('initwes@UI',...)
Ext.globalEvents.fireEventArgs('wes4UI',...)
```
## backend userman auth:
```js
wes.broadcast('login@um',...)
wes.broadcast('auth@um',...)
wes.broadcast('out@um',...)
```
## backend userman wes:
```js
'errdev@um', 'initwes@um', 'Usts@um', 'usts@um', 'uncaught@global'
```
