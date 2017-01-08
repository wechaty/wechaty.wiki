[![NPM Version](https://badge.fury.io/js/wechaty.svg)](https://badge.fury.io/js/wechaty) [![Downloads](http://img.shields.io/npm/dm/wechaty.svg?style=flat-square)](https://npmjs.org/package/wechaty)

```shell
$ npm install --save wechaty

$ node mybot.js
```

You might be asked for install the `chromedriver`, depends on which platform you are.

#### mirror for npm:
```
npm install -g cnpm
```
to switch back and forth:
```
cat > .npmrc
# registry=http://r.cnpmjs.org/
registry=http://registry.npmjs.org/
^D
```
--------

Release a `next` to `latest`

```shell
$ npm dist-tag add wechaty@0.5.2 latest
```

package.json

```json
{
  "publishConfig": {
    "tag": "next"
  }
}
```

#### Git push a Single Tag

```shell
$ NO_HOOK=1 git push origin <tag_name>
```

`NO_HOOK` is introduced here because if we are using the `pre-push` hook, then we need to disable it in order to push tag. The `pre-push` script file for Wechaty lives [here](https://github.com/wechaty/wechaty/blob/master/bin/pre-push)

See Also: 

* [One simple trick for JavaScript package maintainers to avoid breaking their user’s software and to ship stable releases](https://blog.greenkeeper.io/one-simple-trick-for-javascript-package-maintainers-to-avoid-breaking-their-user-s-software-and-to-6edf06dc5617) How to make use of npm’s package distribution tags to create release channels just like Google Chrome’s 
* http://stackoverflow.com/a/5195913/1123955