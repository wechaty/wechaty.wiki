## 1. How to get the permanent id for a contact
You can get the unique ID for a contact/room by contact.id and room.id. However, this id will not keep consistent across Web Sessions.
You can use `contact.alias('uniqueId')` to  set an alias for the contact, and find contact by alias using `Contact.find({alias: 'uniqueId'})`.

Related issues: 
* [#90](https://github.com/wechaty/wechaty/issues/90) 请问可以获取到群号吗？
* [#133](https://github.com/wechaty/wechaty/issues/133) 请问有办法取得个人和群的唯一标识吗？或者有没有办法自己构建

## 2. How to get the permanent id for a room
You cannot do this fully automated. But you can set the bot's roomAlias in a room when you want to identify the room, check both topic and bots' roomAlias in the room using `room.alias('bot')`

Related issues: 
* [#201](https://github.com/wechaty/wechaty/issues/201) [new feature] set bot's nickname in the group
* [#90](https://github.com/wechaty/wechaty/issues/90) 请问可以获取到群号吗？
* [#274](https://github.com/wechaty/wechaty/issues/274) Anyone as a solution to solve problem about cannot get room uniqueId?

## 3. I have problem with `npm install chromedriver`

If your server is inside China, use CDN instead of installing directly will great help you to get it done.

```shell
npm install chromedriver --chromedriver_cdnurl=https://npm.taobao.org/mirrors/chromedriver
```

Thanks @[mukaiu](https://github.com/mukaiu)

Related issues: 
* [#99](https://github.com/wechaty/wechaty/issues/99) chromedriver error

## 4. Why doesn't the entire project use the semicolon?

It's just author's favorite.

And I'm also supporting to not use semicolons, because of:
1. <http://blog.izs.me/post/2353458699/an-open-letter-to-javascript-leaders-regarding>
1. <http://inimino.org/~inimino/blog/javascript_semicolons>
1. <https://www.youtube.com/watch?v=gsfbh17Ax9I>

So I would like to suggest all my friends to not use the semicolon, which is a _JS Standard Code Style_.

[![JS Standard Coding Style](https://cdn.rawgit.com/feross/standard/master/badge.svg)](https://standardjs.com/rules.html#semicolons)

> No semicolons. 

Related PR:
* [#362](https://github.com/Chatie/wechaty/pull/362/files/3c3c9ef92b05149ab5813248d454943102ccdcd3..fe29a6c154bc64a603d934c7954c538c38e2ea60#r111056262)

## 5. How to send the message without onMessage?

Send message to one room
```ts
const r = await Room.find({topic: 'room name'})
r.say('hello room')
```

Send message to one contact
```ts
const c = await Contact.find({name: 'contact name'})
c.say('hello room')
```
See more example at https://github.com/Chatie/wechaty/wiki/Example

Related issues: 
* [#446](https://github.com/Chatie/wechaty/issues/446) how to send mesage without onMessage
* [#200](https://github.com/Chatie/wechaty/issues/200) [new feature] Forward Message
* [#89](https://github.com/Chatie/wechaty/issues/89) Wechaty.send() error when send message to the room
* [#41](https://github.com/Chatie/wechaty/issues/41) [New Feature] send message by branding new method: say() 

## 6. How to Install & Run Wechaty using npm instead of docker?
1. install google chrome
```shell
sudo apt-get update
sudo apt-get install libxss1 libappindicator1 libindicator7
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome*.deb
sudo apt-get install -f
```
2. set up wechaty 
```shell
cd wechaty
npm install
cd script
bash xvfb.sh
export DISPLAY=':99.0'
```
3. run wechaty
```
npm run ts-node example/ding-dong-bot.ts
```
Related issues:
* [#48](https://github.com/Chatie/wechaty/issues/48) How to Install & Run Wechaty in Linux Server
* [#463](https://github.com/Chatie/wechaty/issues/463) Always getSession timeout 
* [#30](https://github.com/Chatie/wechaty/issues/30) ChromeDriver PATH problem
* [#442](https://github.com/Chatie/wechaty/issues/442) How to run outside of docker? Get error `initChromeDriver() got invalid driver` 
* [#423](https://github.com/Chatie/wechaty/issues/423) can't run the example
* [#106](https://github.com/Chatie/wechaty/issues/106) PuppetWebBrowserDriver valid() getSession() rejected: unknown error: cannot find Chrome binary

## 7.How to multiple robots in a same project and non-interference each other?

Currently, Wechaty can only have one instance, so you have to use the singleton method to initiate Wechaty:

```ts
const bot = Wechaty.instance()
```
The reason we only can have one instance is a little bit complicated. Hope we can get rid of this limitation in the future release.

If you need multiple Wechaty ChatBot, I suggest you run multiple Node.js instances to do that.

Related issues:
* [#281](https://github.com/Chatie/wechaty/issues/271) how I can use multiple robots in a same project and non-interference each other?
* [#451](https://github.com/Chatie/wechaty/issues/451) Contact.findAll with multi wechaty instance

Related blog:
* [Interact Wechaty with Ruby on Rails from scratch](https://blog.chatie.io/2017/04/21/interact-wechaty-with-ruby-on-rails-from-scratch.html) The blog demonstrated how to use ONE central controller to manage MANY Wechaty Bots by an HTTP API

## 9. Why are the entire project writing in English?

First, it's the author's choice: he wants to practice English by writing more.

Second, according to [PEP8 from Python](https://www.python.org/dev/peps/pep-0008/#comments):
> ... coders from non-English speaking countries: please write ... in English, unless you are 120% sure that the code will never be read by people who don't speak your language.


## 10. Get ERROR: can not found bot file: mybot.js when using docker to start wechaty.

First, please make sure you have the file `mybog.js`, if you get error again, maybe is the following reason:

**SELinux** is enabled by default with `CentOS` installation. (`Ubuntu` default installation had never seen this.)

We found this case in the issue: the `root` user has no permission to read directory, what you need to do is to run:

```shell
setenforce 0
```

`setenforce 0` will disable SELinux for you.


Related blog:
* [Find if permission denied errors are caused by SELinux](https://www.mysysadmintips.com/linux/servers/587-find-if-permission-denied-error-is-caused-by-selinux)

Related issues:
* [#66](https://github.com/Chatie/wechaty/issues/66#issuecomment-374086724) Dockerize Wechaty for easy start


## 11. How to run a new wecahty-puppet-padchat.

### NPM

#### 1. Install
```shell
npm install wechaty@next
```

#### 2. Run

- Get `WECHATY_PUPPET_PADCHAT_TOKEN` from [#1296](https://github.com/Chatie/wechaty/issues/1296)
- Set `WECHATY_PUPPET_PADCHAT_TOKEN` and Set `WECHATY_PUPPET=padchat`

#### 3. Start Command
```shell
WECHATY_PUPPET_PADCHAT_TOKEN=your_padchat_token WECHATY_PUPPET=padchat node examples/ding-dong-bot.js

```

### Docker

#### 1. Install
```shell
docker pull zixia/wechaty:latest
```

#### 2. Run

- Get `WECHATY_PUPPET_PADCHAT_TOKEN` from #1296 

- Set `WECHATY_PUPPET_PADCHAT_TOKEN` and Set `WECHATY_PUPPET=padchat`

#### 3. Start Command

```shell
docker run -t -i  -e WECHATY_PUPPET="padchat" -e WECHATY_PUPPET_PADCHAT_TOKEN="your token"  --volume="$(pwd)":/bot --name=wechaty zixia/wechaty:latest examples/ding-dong-bot.ts
```

Related issue:
* [#1361](https://github.com/Chatie/wechaty/issues/1361)
