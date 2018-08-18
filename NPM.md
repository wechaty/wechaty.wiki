[![NPM Version](https://badge.fury.io/js/wechaty.svg)](https://badge.fury.io/js/wechaty) [![Downloads](http://img.shields.io/npm/dm/wechaty.svg?style=flat-square)](https://npmjs.org/package/wechaty)

```shell
$ npm install --save wechaty
$ node mybot.js
```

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

## Have problem in `npm install chromedriver`

If your server is inside China, use CDN instead of install directly will great help you to get it done.
```
npm install chromedriver --chromedriver_cdnurl=https://npm.taobao.org/mirrors/chromedriver
```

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

## How to public a scoped package on NPM for free

```shell
npm login --scope=chatie
npm --access=public publish
```

* [publishing scoped module](https://github.com/npm/npm/issues/12194#issuecomment-279226735)
* [solving npm’s hard problem: naming packages](http://blog.npmjs.org/post/116936804365/solving-npms-hard-problem-naming-packages)
* [Working with scoped packages](https://docs.npmjs.com/getting-started/scoped-packages)

## See Also: 

* [One simple trick for JavaScript package maintainers to avoid breaking their user’s software and to ship stable releases](https://blog.greenkeeper.io/one-simple-trick-for-javascript-package-maintainers-to-avoid-breaking-their-user-s-software-and-to-6edf06dc5617) How to make use of npm’s package distribution tags to create release channels just like Google Chrome’s 
* http://stackoverflow.com/a/5195913/1123955

## PUBLISH

When we need to publish a STABLE version(the minor version is even), we need to make sure the following modules is all STABLE version:

- [ ] wechaty-puppet Publish `wechaty-puppet@latest`
- [ ] wechaty Update to `wechaty-puppet@latest`, then publish `wechaty@next`
- [ ] wechaty-puppet-puppeteer Update `wechaty-puppet@latest`, then publish `wechaty-puppet-xxx@latest`
- [ ] wechaty-puppet-mock Update `wechaty-puppet@latest`, then publish `wechaty-puppet-xxx@latest`
- [ ] wechaty-puppet-wechat4u Update `wechaty-puppet@latest`, then publish `wechaty-puppet-xxx@latest`
- [ ] wechaty-puppet-padchat Update `wechaty-puppet@latest`, then publish `wechaty-puppet-xxx@latest`
- [ ] wechaty-puppet-ioscat Update `wechaty-puppet@latest`, then publish `wechaty-puppet-xxx@latest`
- [ ] wechaty-puppet-hostie Update `wechaty-puppet@latest`, then publish `wechaty-puppet-xxx@latest`
- [ ] wechaty Publish `wechaty@latest`

