Example from https://github.com/olecom/supromongod/commit/5aed49a28f5b2ed2f263526381437ee5a5b734f2

Just assign permissions to `cfg.rbac.can`.

Also this app module's init runs before auth module, thus `app.use` is handled to module loader to be applied after auth module init.

```js
    if(!cfg.rbac){
        cfg.rbac = { can: { }}
    }
    // add `can` for toolbar with daemon handlers
    cfg.rbac.can['App.supromongod.view.ControlTools'] = true
    cfg.rbac.can['/supromongod/lib/'] = true

    return {
        css:['/css/' + name + '/css'],
        js: ['/' + name + '/app_front_' + name ],
        app_use: app_use,// call this *after* `mwBasicAuthorization()`
        cfg: cfg
    }
```