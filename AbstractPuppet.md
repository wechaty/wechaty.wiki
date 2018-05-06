## 1. CONSTRUCTOR

![abstract puppet](image/abstract-info.png)

### 1.1 Core directory
under src folder:

* [src/puppet](https://github.com/Chatie/wechaty/tree/master/src/puppet) All core puppet abstract class
* [src/puppet-puppeteer](https://github.com/Chatie/wechaty/tree/master/src/puppet-puppeteer) A web solution to connect weChat, Wechaty init implement is by web weChat, which inject js code into chrome.
* [src/puppet-mock](https://github.com/Chatie/wechaty/tree/master/src/puppet-mock) A mock function to connect weChat, not a real implement, for testing other connectors to connect with Wechaty, in other words: a mock solution to implement puppet. This is used for further to connect other solutions, such as iPad, xPosed, iOs, windows client... see more in [README](https://github.com/Chatie/wechaty/tree/master/src/puppet-mock)
* [src/puppet-padchat] A iPad solution to connect weChat is on the way, see [padchat-sdk](https://github.com/binsee/padchat-sdk)
* [src/puppet-ioscat] A iOs solution to connect weChat is on the way.

### 1.2 Other directory

* [src/puppet-config.ts](https://github.com/Chatie/wechaty/blob/master/src/puppet-config.ts) config all puppet name here and set for env. Example as follows:
```ts
/**
 * Wechaty Official Puppet Plugins List
 */
export const PUPPET_DICT = {
  mock:       PuppetMock,
  puppeteer:  PuppetPuppeteer,
  padchat:    PuppetPadChat,
}
```

## 2. RUN

1. Using puppetteer(default) to run [ding-dong-bot](https://github.com/Chatie/wechaty/blob/master/examples/ding-dong-bot.ts)
```
npm run demo
```
2. Using puppet-mock to run [ding-dong-bot](https://github.com/Chatie/wechaty/blob/master/examples/ding-dong-bot.ts)
```
WECHATY_PUPPET=mock npm run demo
```
3.  Using puppet-padchat to run [ding-dong-bot](https://github.com/Chatie/wechaty/blob/master/examples/ding-dong-bot.ts)

```
WECHATY_PUPPET=padchat npm run demo
```

## 3. RULES
1. Using Typescript only 
2. noImplicitAny
3. Strong Typing


## 4. PUBLISH

A Wechaty Puppet is a node package published on NPM that follow a defined convention.

### Structure

#### `package.json`

The `package.json` is a manifest format for describing **Node.js modules**. Wechaty Puppets are built on top of Node modules. It declares dependencies, version, ownership, and other information required to run a plugin in Wechaty. This document describes the schema in detail.

A plugin manifest `package.json` can also contain details about the required configuration. The configuration schema is defined in the `wechaty` field of the `package.json` (This field follow the [JSON-Schema](http://json-schema.org/) guidelines):

```json
{
    "name": "wechaty-puppet-mytest",
    "version": "0.0.1",
    "description": "This is my first Wechaty Puppet",
    "engines": {
        "wechaty": ">=0.16.x"
    },
    "wechaty": {
        "properties": {
            "myConfigKey": {
                "type": "string",
                "default": "it's the default value",
                "description": "It defines my awesome config!"
            }
        }
    }
}
```

You can learn more about `package.json` from the [NPM documentation](https://docs.npmjs.com/files/package.json).

The **package name** must begin with `wechaty-puppet-` and the **package engines** should contain `wechaty`.

#### index.js

The `index.js` is the main entry point of your puppet implementation:

```ts
import { Puppet } from 'wechaty'

export class PuppetMyTest extends Puppet {
  // ... implenmentation here ...
}

export default PuppetMyTest
```

#### Publish Your Puppet

GitBook plugins can be published on [NPM](https://www.npmjs.com/).

To publish a new plugin, you need to create an account on [npmjs.com](https://www.npmjs.com/) then publish it from the command line:

```shell
$ npm publish
```
