## Rationale

#### nodejs.extdirect

IMHO it is a bunch of useless (and so-so) code on top of simple stuff just to make possible former `PHP/Java/C# ext-direct` developers to jump into Node.JS train.

[blog "EXT.DIRECT WITH SENCHA TOUCH"](http://bannockburn.io/2013/06/ext-direct-with-sencha-touch-2-nodejs-expressjs/)

https://github.com/jurisv/nodejs.extdirect

#### ext-server

Very cool. But it is fancy "no-no" stuff and RIP.
- First, UI is much more complex thing than backend.
- Second, why make backend as hard as UI and introduce aliasing/collisions of functionality in dev's head?
- Third, JS is everywhere -- which is OK already!

You are smart UI-wizard, cool! But let your `node.js` backend buddy to develop API in a very simple way as in `npm's` **Design Philosophy**: ["No frameworks. Everything is done using small, simple, standalone modules that work with vanilla Node.js http servers."](https://github.com/npm/npm-www/blob/2b73837ff5d0c662b2ebd1b905efdd131cbbc278/README.md#design-philosophy). That's because ExtJS has a very high learning curve.

https://github.com/xenophy/ext-server

#### extjs-node, extnode, nextjs, etc., etc.

Same but even older. Ouh, man!

https://github.com/agebrock/extjs-node

https://github.com/brunotavares/extnode/

https://github.com/pschyska/nextjs

https://github.com/xcambar/n-ext

https://github.com/grgur/node-extjs4

https://github.com/storminwalker/node-extjs

https://github.com/storminwalker/node-extjs-express

#### SilkJS extjs4 (V8 but not Node.JS)

https://github.com/mschwartz/SilkJS-extjs4

[ExtJS4 on top of Sync V8 server](http://www.sencha.com/forum/showthread.php?160128-Announcing-SilkJS&p=686620&viewfull=1#post686620). Very cool but RIP. Solving of very difficult but very effective async problem by Node.JS is much better and thus is actively supported effort. GNU/Hurd failed on that, Linux won. But now it's time for async!!!

> The most cited drawback of the event-driven model is
programming difficulty. Threaded programs can be structured
as a single flow of control, using standard linguistic
constructs such as loops across blocking calls. Eventdriven
programs, in contrast, require a series of small callback
functions, one for each blocking operation. Any stackallocated
variables disappear across callbacks. Thus, eventdriven
programs rely heavily on dynamic memory allocation
and are more prone to memory errors in low-level languages
such as C and C++.

Cited from: [Event-driven Programming for Robust Software](http://people.csail.mit.edu/nickolai/papers/dabek-event.pdf)

Picture from: [http://www.aosabook.org/en/twisted.html](http://www.aosabook.org/en/twisted.html)

![image](https://cloud.githubusercontent.com/assets/243627/4876100/8155394c-62b5-11e4-9d79-9002d7b6f3d3.png)
