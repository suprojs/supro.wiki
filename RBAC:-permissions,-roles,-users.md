RBAC: permissions, roles, users

####  app module: userman

Permissions are called `can`s. [wiki page with examples](https://github.com/olecom/supro/wiki/RBAC:-examples)

Goal is to get all `can`s for a user authenticating by one of the roles.

Live Demo: http://supro.dela.by:3007/

(users as in text below: `dev, admin, test, utest:` `pass` is self)

####  Types of `can`s:
1) `'App.um.wes'`: Access class name as file name  ==>> `'userman/wes.js'` to load into UI

2) `'/um/lib/wes'` || `'/so/'`: backend URL (API calls, CRUD JSON)

3) `'App.view.Window->tools.refresh'`: UI subclass permission (nothing special)

4) `'module.pingback'` || `'modules.*'`: allowed app modules

Any **can** that allows something and is specified in a role definition must have symmetrical deny effect by default (done by `initAuth() && mwBasicAuthorization() @ app_back_userman`).

Apply deny logic:

1) `Can.Static`: hash of (static) files to check permission against
       if address+file is here, then permission to access it is required
       i.e. if not here then access is allowed by default

2) `Can.API`: array of URL prefixes to be checked as API calls
       to access API full URL (or prefix as wildcard) must be listed here
       i.e. if not here then access is denied by default

3) `fuses_can`: special private hash of permissions that can not appear in any further app module as allowing something

####  Logic checklist:

* All `can`s must be defined and assigned true in main `Can` hash before authentication process which constructs `req.session.can`.
* `Can`s that are listed in a role are defined in `Can` by `rbac.init_auth()`. Exception are Secured `can`s. They must be defined in Can explicitly before listed in role.
* Defined `can`s cannot be redefined latter in next modules.
* Secured and fused `Can`s cannot appear in any form (as can or in role) in next modules.

on run (definition with respect to `req.session.can`)

* any undefined API all (e.g. `/um/lib/chat`) is **denied** by default, i.e. if must be explicit permission to allow it
* any undefined static file permission **allows** file to be access by default

####  Compiled `rbac`:
List of `can`s may have arrays-unions for ease of assigning them in roles (`userman/lib/rbac.js`).
[wiki page with examples](https://github.com/olecom/supro/wiki/RBAC:-examples)
```js
{
  fuses_can: { 
    'App.backend.JS': false,
    '/pingback': false,
    'module.*': false 
  }
}

{
  fuses_can: [Function: rbac_api_fuses_can],
  can:
   { backend:
      [ 'App.view.desktop.BackendTools',
        'App.backend.JS',
        '/pingback' ],
     userman:
      [ '/um/',
        'App.um.controller.Userman',
        'App.um.view.Userman',
        'App.um.wes' ],
     chat:
      [ '/um/lib/wes',
        '/um/lib/chat',
        'App.um.wes',
        'App.um.view.Chat',
        'App.um.controller.Chat' ],
     Static:
      { '/view/desktop/BackendTools': false,
        '/backend/JS': false,
        '/um/controller/Userman': false,
        '/um/view/Userman': false,
        '/um/wes': false,
        '/um/view/Chat': false,
        '/um/controller/Chat': false },
     API: [ '/pingback', '/um/', '/um/lib/wes', '/um/lib/chat' ],
     'App.view.desktop.BackendTools': true,
     'App.backend.JS': true,
     '/pingback': true,
     '/um/': true,
     'App.um.controller.Userman': true,
     'App.um.view.Userman': true,
     'App.um.wes': true,
     '/um/lib/wes': true,
     '/um/lib/chat': true,
     'App.um.view.Chat': true,
     'App.um.controller.Chat': true,
     '/view/desktop/BackendTools': true,
     '/backend/JS': true,
     '/um/controller/Userman': true,
     '/um/view/Userman': true,
     '/um/wes': true,
     '/um/view/Chat': true,
     '/um/controller/Chat': true,
     'App.view.Window->tools.refresh': true,
     'module.*': true,
     'module.example': true,
     'module.enjsms': true,
     'module.pingback': true },
  roles:
   { 'developer.local':
      [ [ 'App.view.desktop.BackendTools',
          'App.backend.JS',
          '/pingback' ],
        [ '/um/lib/wes',
          '/um/lib/chat',
          'App.um.wes',
          'App.um.view.Chat',
          'App.um.controller.Chat' ],
        [ '/um/',
          'App.um.controller.Userman',
          'App.um.view.Userman',
          'App.um.wes' ],
        'App.view.Window->tools.refresh',
        'module.*' ],
     'admin.local':
      [ 'App.view.desktop.BackendTools',
        'module.example',
        'module.enjsms',
        [ '/um/lib/wes',
          '/um/lib/chat',
          'App.um.wes',
          'App.um.view.Chat',
          'App.um.controller.Chat' ] ],
     'enjsms+chat':
      [ 'module.enjsms',
        [ '/um/lib/wes',
          '/um/lib/chat',
          'App.um.wes',
          'App.um.view.Chat',
          'App.um.controller.Chat' ] ],
     'user.test':
      [ 'module.enjsms',
        'App.um.wes',
        'App.um.controller.Chat',
        'App.um.view.Chat',
        '/um/lib/wes',
        '/um/lib/chat' ] },
  users:
   { dev:
      { id: 'dev',
        pass: '9d4e1e23bd5b727046a9e3b4b7db57bd8d6ee684',
        roles: [ 'developer.local', 'admin.local' ],
        name: 'full dev login' },
     admin:
      { id: 'admin',
        pass: '9d4e1e23bd5b727046a9e3b4b7db57bd8d6ee684',
        roles: [ 'admin.local' ],
        name: 'admin login' },
     test:
      { id: 'test',
        pass: '9d4e1e23bd5b727046a9e3b4b7db57bd8d6ee684',
        roles: [ 'enjsms+chat' ],
        name: 'test login' },
     utest:
      { pass: '9d4e1e23bd5b727046a9e3b4b7db57bd8d6ee684',
        roles: [ 'user.test' ],
        name: 'Test User' } },
  merge: [Function: merge_rbac_from_others],
  mwRBAC: [Function: mwRBAC]
}
```
