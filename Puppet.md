## WECHATY PUPPET LIST

### 1. For Puppet User

| Wechaty Puppet                                                         | Backend Protocol            | Npm Name                 | Npm Version                                                               | Stage   |
| :----------------------------------------------------------------------| :---------------------------| :------------------------| :-------------------------------------------------------------------------| :-------|
| [PuppetPuppeteer](https://github.com/Chatie/wechaty-puppet-puppeteer)  | Web API via Browser Hooking | wechaty-puppet-puppeteer | ![PuppetPuppeteer](https://badge.fury.io/js/wechaty-puppet-puppeteer.svg)<br />[![npm (tag)](https://img.shields.io/npm/v/wechaty-puppet-puppeteer/next.svg)](https://www.npmjs.com/package/wechaty-puppet-puppeteer?activeTab=versions) | ![Stage:Release](https://img.shields.io/badge/Stage-Release-green.svg)  |
| [PuppetPadchat](https://github.com/lijiarui/wechaty-puppet-padchat)    | iPad Protocol               | wechaty-puppet-padchat   | ![PuppetPadchat](https://badge.fury.io/js/wechaty-puppet-padchat.svg) <br /> [![npm (tag)](https://img.shields.io/npm/v/wechaty-puppet-padchat/next.svg)](https://www.npmjs.com/package/wechaty-puppet-padchat?activeTab=versions)    | ![Stage:Release](https://img.shields.io/badge/Stage-Beta-yellow.svg)    |
| [PuppetWechat4u](https://github.com/Chatie/wechaty-puppet-wechat4u)    | Web API via HTTP            | wechaty-puppet-wechat4u  | ![PuppetWechat4u](https://badge.fury.io/js/wechaty-puppet-wechat4u.svg) <br /> [![npm (tag)](https://img.shields.io/npm/v/wechaty-puppet-wechat4u/next.svg)](https://www.npmjs.com/package/wechaty-puppet-wechat4u?activeTab=versions)  | ![Stage:Release](https://img.shields.io/badge/Stage-Alpha-red.svg)      |
| [PuppetIoscat](https://github.com/linyimin-bupt/wechaty-puppet-ioscat) | iPhone App Hooking          | wechaty-puppet-ioscat    | ![PuppetIoscat](https://badge.fury.io/js/wechaty-puppet-ioscat.svg) <br /> [![npm (tag)](https://img.shields.io/npm/v/wechaty-puppet-ioscat/next.svg)](https://www.npmjs.com/package/wechaty-puppet-ioscat?activeTab=versions)      | ![Stage:Release](https://img.shields.io/badge/Stage-Alpha-red.svg)      |
| TBW                                                                    | Android Hook                | Android                  | 0.0.0                                                                     | ![Stage:Release](https://img.shields.io/badge/Stage-Plan-lightgrey.svg) |
| TBW                                                                    | Win32 Hook                  | Win32                    | 0.0.0                                                                     | ![Stage:Release](https://img.shields.io/badge/Stage-Plan-lightgrey.svg) |

### 2. For Puppet Builder

| Wechaty Puppet                                              | Backend Protocol    | Npm Name            |  Npm Version                                                    | Stage   |
| :-----------------------------------------------------------| :-------------------| :-------------------| :---------------------------------------------------------------| :-------|
| [Puppet](https://github.com/Chatie/wechaty-puppet)          | Abstract Base Class | wechaty-puppet      | ![Puppet](https://badge.fury.io/js/wechaty-puppet.svg) <br /> [![npm (tag)](https://img.shields.io/npm/v/wechaty-puppet/next.svg)](https://www.npmjs.com/package/wechaty-puppet?activeTab=versions)         | ![Stage:Release](https://img.shields.io/badge/Stage-Release-green.svg) |
| [PuppetMock](https://github.com/Chatie/wechaty-puppet-mock) | Mocking             | wechaty-puppet-mock | ![PuppetMock](https://badge.fury.io/js/wechaty-puppet-mock.svg) <br /> [![npm (tag)](https://img.shields.io/npm/v/wechaty-puppet-mock/next.svg)](https://www.npmjs.com/package/wechaty-puppet-mock?activeTab=versions)| ![Stage:Release](https://img.shields.io/badge/Stage-Release-green.svg) |

### 3. Puppet Compatible Table
| API Support | wechat4u &<br />puppeteer | padchat |
| --- | :---: | :---: |
| Permanent Contact.id  | No | Yes |
| Permanent Room.id | No | Yes | 
| Wechaty.say(Contact) | No | Yes |
| Contact.friend() | No | Yes |
| Contact.say(Contact) | No | Yes |
| Room.qrcode() | No | Yes |
| Room.create(contactList, [topic]) | No | Yes |
| Room.say(Contact) | No | Yes | 
| Room.add(Contact) | No | Yes |
| Room.del(Contact) | No | Yes | 
| Room.quit() | No | Yes | 
| Room.announce([text]) | No | Yes | 
| Room.qrcode() | No | Yes |
| Room.owner() | No | Yes | 
| Message.say(Contact) | No | Yes | 
| Message.toFileBox() | Yes | Yes for Image/Audio/Video<br />No for other Attachments |
| Message.toContact() | No | No for Image/Audio/Video<br />No for other Attachments | 

## WHAT IS WECHATY PUPPET

The term `Puppet` in Wechaty is a name that we had picked up to describe part of our system: Puppet is an Abstract Class for implementing plugins, the plugins are the component that helps Wechaty to control the Wechat, that's the reason we call it `puppet`.

Plugins are named PuppetXXX, like PuppetPuppeteer is using the chrome puppeteer to control the WeChat Web API via a chrome browser, PuppetPadchat is using the WebSocket protocol to connect with a Protocol Server for controlling an iPad program.

For a deeper understanding of the Puppet in Wechaty, you can read its source code if you like at <https://github.com/Chatie/wechaty-puppet/blob/master/src/puppet.ts>

![abstract puppet](image/abstract-info.png)

### Puppet

All core puppet abstract class

* Repository: <https://github.com/Chatie/wechaty-puppet>
* Documentation: <https://chatie.io/wechaty-puppet/typedoc/classes/puppet.html>

### PuppetPuppeteer

A web solution to connect weChat, Wechaty init implement is by web weChat, which inject js code into chrome.

### PuppetMock

A mock function to connect weChat, not a real implement, for testing other connectors to connect with Wechaty, in other words: a mock solution to implement puppet. This is used for further to connect other solutions, such as iPad, Xposed, iOs, windows client... 

### PuppetPadchat

An iPad solution to connect weChat

### PuppetIos

An iOs solution to connect weChat is on the way.

## RUN

1. Using puppet-mock to run [ding-dong-bot](https://github.com/Chatie/wechaty/blob/master/examples/ding-dong-bot.ts)
```
WECHATY_PUPPET=mock npm start
```
3.  Using puppet-padchat to run [ding-dong-bot](https://github.com/Chatie/wechaty/blob/master/examples/ding-dong-bot.ts)

```
WECHATY_PUPPET=padchat npm start
```

## PUBLISH

A Wechaty Puppet is a node package published on NPM that follow a defined convention.

### How to implement a wechaty puppet

related tutorial: [How to implement a wechaty-puppet](https://github.com/lijiarui/wechaty-puppet-padchat/issues/33)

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

Wechaty Puppet can be published on [NPM](https://www.npmjs.com/).

To publish a new Puppet, you need to create an account on [npmjs.com](https://www.npmjs.com/) then publish it from the command line:

```shell
$ npm publish
```

## 5. PUPPET INTRO

### Puppeteer (PuppetWeb)

* [Powered by WebDriver: Wechaty 101](https://blog.chatie.io/wechaty-101-presentation/)

### PuppetAndroid

#### Talks

* [BSides Rochester 2016: Jamie Geiger: Android Application Function Hooking with Xposed](https://www.youtube.com/watch?v=xE6Tv7FJzkE)
* [Android Application Function hooking with Xposed](https://docs.google.com/presentation/d/1pZGH-1g6Sz4DzryFmz0YQmSVAntfKsbsN8pHdhFfbww/edit#slide=id.g10f37f6a58_0_6)

#### Links

* [在Genymotion中使用微信](https://blog.slinuxer.com/2015/09/在genymotion中使用微信)
* [使用Android模拟器实现多个微信的运行](http://www.cfan.com.cn/2016/0419/125806.shtml)
* [XPrivacy破解微信禁止模拟器登录](https://gqqnbig.me/2015/01/18/破解微信禁止模拟器登录/)
* [Yet another Docker container with Android SDK and Android emulator](https://github.com/tracer0tong/android-emulator)
* [Android and emulator with gradle cache.](https://hub.docker.com/r/ksoichiro/android-emulator/)
* [Appium Server setup to automate android testing on real devices](https://github.com/appium/appium-docker-android)
* [Hooking WeChat using Xposed for incoming messages](http://stackoverflow.com/questions/40375695/hooking-wechat-using-xposed-for-incoming-messages)
* [Xposed module for WhatsApp - The module hooks methods of standard WhatsApp application.](https://github.com/suraj0208/WhatsappExtensions)
* [微控工具xp模块-开发版[微信(wechat)二次开发模块]sdk微信机器人demo](https://github.com/weechatfly/wtoolsdkrobot)
* [微信主题](https://github.com/chaojimiaomiao/colorful_wechat)
* [微信阻止撤回](https://github.com/rarnu/wechat_no_revoke)
* [微信二次开发xposed模块sdk群发demo](https://github.com/weechatfly/wtoolbatchmsgs)
* [WechatLuckyMoney(微信红包插件)](https://github.com/veryyoung/WechatLuckyMoney)
* [wtoolxposed sdk](https://github.com/weechatfly/wtoolxposed)
* [PyMicroChat 基于Android版的Wechat通讯协议研究项目](https://github.com/InfiniteTsukuyomi/PyMicroChat)
* [微信安卓客户端逆向分析](https://impakho.com/post/wechat-android-client-hack)

- [Android Device Changer](http://repo.xposed.info/module/com.bigsing.changer)

更多Wechaty相关Xposed模块:

* <http://repo.xposed.info/module-overview> 搜索"微信"/"Wechat"
* [利用 Xposed 快速实现一个简易微信机器人](https://blankeer.github.io/2018/05/09/%E5%88%A9%E7%94%A8-Xposed-%E5%BF%AB%E9%80%9F%E5%AE%9E%E7%8E%B0%E4%B8%80%E4%B8%AA%E7%AE%80%E6%98%93%E5%BE%AE%E4%BF%A1%E6%9C%BA%E5%99%A8%E4%BA%BA/)
* [Wechat Spellbook 是一个使用Kotlin编写的开源微信插件框架，底层需要 Xposed 或 VirtualXposed 等Hooking框架的支持，而顶层可以轻松对接Java、Kotlin、Scala等JVM系语言。让程序员能够在几分钟内编写出简单的微信插件，随意揉捏微信的内部逻辑。](https://github.com/Gh0u1L5/WechatSpellbook)

### PuppetIos

* [IOS: A Powerful WeChat Robot for Example](https://github.com/iosre/WeChatRobotForExample)
* [专注于非越狱环境下iOS应用逆向研究，从dylib注入，应用重签名到App Hook](https://github.com/Urinx/iOSAppHook)
* [Hook WeChat.app on non-jailbroken devices](https://github.com/yulingtianxia/FishChat)
* [Make WeChat Great Again](http://yulingtianxia.com/blog/2017/02/28/Make-WeChat-Great-Again/)
* [如何在逆向工程中 Hook 得更准 - 微信屏蔽好友&群消息实战](http://yulingtianxia.com/blog/2017/03/06/How-to-hook-the-correct-method-in-reverse-engineering/)
* [CaptainHook Tweak、Logos Tweak and Command-line Tool、Patch iOS Apps, Without Jailbreak.](https://github.com/AloneMonkey/MonkeyDev)

### PuppetPad

* [padchat-sdk 微信ipad协议终端sdk](https://github.com/binsee/padchat-sdk)

### PuppetWine

* [微信(WeChat)电脑端多开研究+源码](http://anhkgg.com/wechat-multi-pc/)
* [C/C++ Memory Hacking — API Call Hooking | Intercepting API calls](https://www.youtube.com/watch?v=knPMS01QbxU)
* [如何实现Hook替换Windows上的AP函数](http://blog.csdn.net/friendan/article/details/12226201)

### PuppetMac

* [两行代码组织 Mac 微信撤回消息](https://juejin.im/entry/58d8bdff570c350058e1d210)

### PuppetPhp

* [ipad协议http接口服务](https://github.com/fastgoo/ipadchat-api)

## 6. PUPPET FAQ

## RESOURCES

### Frida

Frida is a framework which allows us to inject JavaScript into native running applications for Android/iOS/Win32/Linux.

* [Prototyping And Reverse Engineering With Frida by Jay Harris](https://www.youtube.com/watch?v=cLUl_jK59EM)
* [FSCONS 2017 - Karl Trygve Kalleberg - Taking back control of the software running on your hardware](https://www.youtube.com/watch?v=xBzLOLlQMLo)
