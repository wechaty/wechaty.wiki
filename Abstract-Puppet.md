# 1. CONSTRUCTOR

![abstract puppet](image/abstract-info.png)

## 1.1 Core directory
under src folder:

* [src/puppet](https://github.com/Chatie/wechaty/tree/master/src/puppet) All core puppet abstract class
* [src/puppet-puppeteer](https://github.com/Chatie/wechaty/tree/master/src/puppet-puppeteer) A web solution to connect weChat, Wechaty init implement is by web weChat, which inject js code into chrome.
* [src/puppet-mock](https://github.com/Chatie/wechaty/tree/master/src/puppet-mock) A mock function to connect weChat, not a real implement, for testing other connectors to connect with Wechaty, in other words: a mock solution to implement puppet. This is used for further to connect other solutions, such as iPad, xPosed, iOs, windows client... see more in [README](https://github.com/Chatie/wechaty/tree/master/src/puppet-mock)
* [src/puppet-padchat] A iPad solution to connect weChat is on the way, see [padchat-sdk](https://github.com/binsee/padchat-sdk)
* [src/puppet-ioscat] A iOs solution to connect weChat is on the way.

## 1.2 Other directory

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

# 2. RUN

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

# 3. RULES
1. Using Typescript only 
2. noImplicitAny
3. Strict Typings

