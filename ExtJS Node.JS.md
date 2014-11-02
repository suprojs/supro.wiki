## Rationale

#### nodejs.extdirect

IMHO it is a bunch of useless (and so-so) code on top of simple stuff just to make possible former `PHP/Java/C# ext-direct` developers to jump into Node.JS train.

[blog "EXT.DIRECT WITH SENCHA TOUCH"](http://bannockburn.io/2013/06/ext-direct-with-sencha-touch-2-nodejs-expressjs/)

https://github.com/jurisv/nodejs.extdirect

#### ext-server

Very cool. But it is fancy "no-no" stuff and RIP.
- First, UI is much more complex thing than backend.
- Second, why make backend as hard as UI and introduce aliasing/collisions of functionality in dev's head?
- Third, JS is everywhere -- which is OK already! Let you node.js buddy to develop API in very simple as `npm` way. That's because ExtJS has a very high learning curve.

https://github.com/xenophy/ext-server

#### extjs-node, extnode, nextjs

Same but even older. Ouh, man!

https://github.com/agebrock/extjs-node

https://github.com/brunotavares/extnode/

https://github.com/pschyska/nextjs

https://github.com/xcambar/n-ext

https://github.com/grgur/node-extjs4

https://github.com/storminwalker/node-extjs

https://github.com/storminwalker/node-extjs-express

#### SilkJS extjs4 (V8 but not Node.JS)

[ExtJS4 on top of Sync V8 server](http://www.sencha.com/forum/showthread.php?160128-Announcing-SilkJS&p=686620&viewfull=1#post686620). Very cool but RIP. Solving of very hard but very effective async problem by Node.JS is much better and thus is actively supported effort. GNU/Hurd failed on that, Linux won. But now it's time for async!!!

https://github.com/mschwartz/SilkJS-extjs4
