[There is some licensing crap flowing inside Sencha.](http://www.sencha.com/forum/showthread.php?200033-Public-ExtJS-github-repository!/page5).

I was asked to remove fork of the repo with [defacto GPLed ExtJS 4.2.2](http://web.archive.org/web/20131001121723/http://www.sencha.com/products/extjs/download/):

Here is version to be used with SUPRO: **https://github.com/suprojs/extjs-4.2**

which has:
* bug fixes,
* speed and usability optimizations,
* some really needed API changes.

Hope FSF member #6835 -- Sencha -- is not going to punish or sue...

***
#### Working in Open Source?
```
Ext JS 4.2.2 is also available under the GPLv3 for open source projects,
which may require the release of your code. First, make sure your
project meets our requirements. Download the GPL version:
```
***

## (obsolete) Main `ext-all-nw.js` fix to load it in `node-webkit`
https://gist.github.com/olecom/4ff4614a7f42aeb3de00

----
So for now i just share screenshot of my patches against `ext-all-debug.js` which i strip by `https://github.com/suprojs/supro/blob/master/_strip_ExtJS4_nw.sh` and use as `ext-all-nw.js`.

 

![image](https://cloud.githubusercontent.com/assets/243627/4695921/0b8b48e4-581c-11e4-8969-02e367bdad36.png)

As patches are not framework itself, i want to share some optimizations here (in reverse order):

[[OLE] Ext.store.loadRecords: optimize](https://gist.github.com/olecom/8167d3969d167c7aa40f)

[[FEAT] Ext.data.Store: optimize `totalCount`](https://gist.github.com/olecom/ec6578d0dd27a70d67a0)

[[FEAT] Ext.data.Store.clearFilter: optimize](https://gist.github.com/olecom/ff94db1a73b65febb905)

[[OLE] Ext.define: optimize for the most likely code path](https://gist.github.com/olecom/4ab4cdf8c7e437eb632e)

[[OLE] Ext.define: V8 optimize e.g. don't use `apply` && `arguments`](https://gist.github.com/olecom/a1ef3cfb72e227cc7c4b)

[[OLE] enable/disable: check `me.disabled` before run; don't use `delete`](https://gist.github.com/olecom/9863b45e81638b077104)

#### License
```
Ext JS 4.2 - JavaScript Library
Copyright (c) 2006-2013, Sencha Inc.
All rights reserved.
licensing@sencha.com

http://www.sencha.com/license

Open Source License
------------------------------------------------------------------------------------------
This version of Ext JS is licensed under the terms of the Open Source GPL 3.0 license. 

http://www.gnu.org/licenses/gpl.html

There are several FLOSS exceptions available for use with this release for
open source applications that are distributed under a license other than GPL.

* Open Source License Exception for Applications

  http://www.sencha.com/products/floss-exception.php

* Open Source License Exception for Development

  http://www.sencha.com/products/ux-exception.php
```
