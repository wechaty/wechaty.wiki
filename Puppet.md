### OVERVIEW

Learn more about Wechaty Puppet at <https://github.com/wechaty/wechaty-puppet/wiki>

- Puppet Directory: https://github.com/wechaty/wechaty-puppet/wiki/Directory
- Puppet Compatibility Table: https://github.com/wechaty/wechaty-puppet/wiki/Compatibility
- Puppet Development Guide: https://github.com/wechaty/wechaty-puppet/wiki/Development
- Puppet Related Links: https://github.com/wechaty/wechaty-puppet/wiki/Links

## WHAT IS WECHATY PUPPET

The term `Puppet` in Wechaty is a name that we had picked up to describe part of our system: Puppet is an Abstract Class for implementing plugins, the plugins are the component that helps Wechaty to control the Wechat, that's the reason we call it `puppet`.

Plugins are named PuppetXXX, like PuppetPuppeteer is using the chrome puppeteer to control the WeChat Web API via a chrome browser, PuppetPadchat is using the WebSocket protocol to connect with a Protocol Server for controlling an iPad program.

For a deeper understanding of the Puppet in Wechaty, you can read its source code if you like at <https://github.com/wechaty/wechaty-puppet/blob/master/src/puppet.ts>

![abstract puppet](image/abstract-info.png)

### Puppet

All core puppet abstract class

* Repository: <https://github.com/wechaty/wechaty-puppet>
* Documentation: <https://wechaty.github.io/wechaty-puppet/typedoc/classes/puppet.html>

### PuppetPuppeteer

A web solution to connect weChat, Wechaty init implement is by web weChat, which inject js code into chrome.

### PuppetMock

A mock function to connect weChat, not a real implement, for testing other connectors to connect with Wechaty, in other words: a mock solution to implement puppet. This is used for further to connect other solutions, such as iPad, Xposed, iOs, windows client... 

### PuppetPadchat

An iPad solution to connect weChat

### PuppetIos

An iOS solution to connect weChat is on the way.

## RUN

1. Using [wechaty-puppet-mock](https://www.npmjs.com/package/wechaty-puppet-mock) to run [ding-dong-bot](https://github.com/wechaty/wechaty/blob/master/examples/ding-dong-bot.ts)
```
WECHATY_PUPPET=wechaty-puppet-mock npm start
```
2.  Using [wechaty-puppet-padpro](https://www.npmjs.com/package/wechaty-puppet-padpro) to run [ding-dong-bot](https://github.com/wechaty/wechaty/blob/master/examples/ding-dong-bot.ts)

```
WECHATY_PUPPET=wechaty-puppet-padpro npm start
```