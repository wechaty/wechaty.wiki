[![NPM Version](https://badge.fury.io/js/wechaty.svg)](https://badge.fury.io/js/wechaty) [![Downloads](http://img.shields.io/npm/dm/wechaty.svg?style=flat-square)](https://npmjs.org/package/wechaty)

```shell
$ npm install --save wechaty
$ npm install --save chromedriver

$ node mybot.js
```

The above shell commands assume that you are using the default WECHATY_HEAD(which is chrome). If you have met any issue like [ChromeDriver could not be found #164](https://github.com/wechaty/wechaty/issues/164), please go to issue page and leave a comment over there.

## Use NPM in China

There could be some issue when using `npm install` in China due to Internet Censorship by GFW(Great Fire Wall).

If you have this kind of issue, you need to switch to use NPM Registry Mirror from Taobao instead of using the default NPM Registry.

You can start to use NPM Registry Mirror from Taobao by any of the following three methods:

### 1. Temporary

```shell
npm --registry https://registry.npm.taobao.org install wechaty
```

### 2. Permanently

```shell
npm config set registry https://registry.npm.taobao.org

npm install wechaty
```

### 3. Alias

```shell
alias cnpm="npm --registry=https://registry.npm.taobao.org \
    --cache=$HOME/.npm/.cache/cnpm \
    --disturl=https://npm.taobao.org/dist \
    --userconfig=$HOME/.cnpmrc"

cnpm install wechaty
```

Learn more about Taobao Mirror for NPM from:
* [Taobao NPM Mirror Official Home](https://npm.taobao.org/)
* [How to use Taobao NPM Mirror](http://www.reverseflower.com/nodejs/mirror/)

## NPM Development Tools

### Publish version `next` to `latest`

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

### Git Push for a Single Tag

```shell
$ NO_HOOK=1 git push origin <tag_name>
```

`NO_HOOK` is introduced here because if we are using the `pre-push` hook, then we need to disable it to push tag. The `pre-push` script file for Wechaty lives [here](https://github.com/wechaty/wechaty/blob/master/bin/pre-push)

## See Also: 

* [One simple trick for JavaScript package maintainers to avoid breaking their user’s software and to ship stable releases](https://blog.greenkeeper.io/one-simple-trick-for-javascript-package-maintainers-to-avoid-breaking-their-user-s-software-and-to-6edf06dc5617) How to make use of npm’s package distribution tags to create release channels just like Google Chrome’s 
* http://stackoverflow.com/a/5195913/1123955