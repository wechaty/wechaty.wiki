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

## 3. Where should I put chrome driver, if I downloaded manually.
Put it into one of the directories in your $PATH, and make sure there's no other version of chromedriver in your $PATH.

Related issues: 
* [#99](https://github.com/wechaty/wechaty/issues/99) chromedriver error

## 4. What's the latest version of chromedriver
A) Chromedriver v2.28  
B) Chromedriver v2.9

Which one is the newer version, A) or B)?

~~Error answer: B)~~  
Right answer: A)

Because version v2.28 is newer than v2.9.

Related issues:
* [#99](https://github.com/Chatie/wechaty/issues/99#issuecomment-268179139) 使用2.9最新版的chromedriver出现错误

## 5. Cannot install chromedriver successfully
npm install chromedriver --chromedriver_cdnurl=https://npm.taobao.org/mirrors/chromedriver