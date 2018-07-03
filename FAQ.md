## 1. Why are the entire project writing in English?

First, it's the author's choice: he wants to practice English by writing more.

Second, according to [PEP8 from Python](https://www.python.org/dev/peps/pep-0008/#comments):
> ... coders from non-English speaking countries: please write ... in English, unless you are 120% sure that the code will never be read by people who don't speak your language.

## 2. Why doesn't the entire project use the semicolon?

It's just author's favorite.

And I'm also supporting to not use semicolons, because of:
1. <http://blog.izs.me/post/2353458699/an-open-letter-to-javascript-leaders-regarding>
1. <http://inimino.org/~inimino/blog/javascript_semicolons>
1. <https://www.youtube.com/watch?v=gsfbh17Ax9I>

So I would like to suggest all my friends not to use the semicolon, which is a _JS Standard Code Style_.

[![JS Standard Coding Style](https://cdn.rawgit.com/feross/standard/master/badge.svg)](https://standardjs.com/rules.html#semicolons)

> No semicolons. 

Related PR:
* [#362](https://github.com/Chatie/wechaty/pull/362/files/3c3c9ef92b05149ab5813248d454943102ccdcd3..fe29a6c154bc64a603d934c7954c538c38e2ea60#r111056262)

## 3. How to send the message without onMessage?

Send message to one room
```ts
const room = await Room.find('room name')
room.say('hello room')
```

Send message to one contact
```ts
const contact = await Contact.find('contact name')
contact.say('hello room')
```
See more example at https://github.com/Chatie/wechaty/wiki/Example

Related issues: 
* [#446](https://github.com/Chatie/wechaty/issues/446) how to send mesage without onMessage
* [#200](https://github.com/Chatie/wechaty/issues/200) [new feature] Forward Message
* [#89](https://github.com/Chatie/wechaty/issues/89) Wechaty.send() error when send message to the room
* [#41](https://github.com/Chatie/wechaty/issues/41) [New Feature] send message by branding new method: say() 

## 4. Get ERROR: can not found bot file: xxx.js when using docker to start wechaty.

First, please make sure you have the file `xxx.js`, if you get an error again, please check `SELinux` settings for your linux:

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