Wechaty use ~~[npmlog](https://www.npmjs.com/package/npmlog)~~ [Brolog](https://www.npmjs.com/package/brolog) to output log message. You can set log level by environment variable `WECHATY_LOG` to show log message.

the environment variable `WECHATY_LOG` values:

1. `silly`
1. `verbose`
1. `info` <- the default level
1. `warn`
1. `error`
1. `silent` for disable logging

#### Linux/Darwin(OSX/Mac):

```bash
$ export WECHATY_LOG=verbose
```

#### Win32:

```bat
set WECHATY_LOG=verbose
```

Tips: You may want to have more scroll buffer size in your CMD window in Windows.

```bat
mode con lines=32766
```
> http://stackoverflow.com/a/8775884/1123955
