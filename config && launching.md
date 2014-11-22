There are two ways of launching main `node` process:

* via `node-webkit`; its search order of config files is:
  - `$HOME/.supro.js`; under MS Windows $HOME is `process.env.HOMEDRIVE + process.env.HOMEPATH`
  - `$CWD/config/cfg_default.js`

* via `_devel_backend.sh`; it basically reads hard coded config file into `$NODEJS_CONFIG`, exports it and starts `node`

Manual launching is as simple as:
```sh
cwd$ export NODEJS_CONFIG=`sed 's/\r\n*/\n/g' <$HOME/.supro.js`
cwd$ node app_main/app_back.js 1>./log/file 2>./log/file &
```
To ensure UNIX line endings in any config file `sed` is used.

source: [app_main/app_front.js->load_config()](https://github.com/suprojs/supro/blob/9261fbdecf5adaa5452d0ca790fdc0feb37ad62b/app_main/app_front.js#L403)