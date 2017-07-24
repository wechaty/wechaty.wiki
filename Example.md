Here's some example bots powered by Wechaty:

1. [ding-dong-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/ding-dong-bot.ts) - Auto Reply Message
1. [contact-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/contact-bot.ts) -	List All Contacts by Wechat ID & Name
1. [friend-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/friend-bot.ts) - Auto Accept Friend Request
1. [media-file-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/media-file-bot.ts) - Save Media Attachment in Message to Local File
1. [speech-to-text-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/speech-to-text-bot.ts) - Convert Voice Message to Text
1. [room-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/room-bot.ts) - Manage Chat Room
1. [tuling123-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/tuling123-bot.ts) - Answer Any Question
1. [api-ai-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/api-ai-bot.ts) - Integrate with api.ai for Intents & Entities
1. [roger-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/roger-bot.ts) - Reply "Roger" to Any Message
1. [telegram-roger-bot.ts](https://github.com/wechaty/wechaty/blob/master/example/telegram-roger-bot.ts) - Roger Bot Uses Wechaty Telegram Bot Adaptor

### How to Run

For example, you want to run `ding-dong-bot`:

```shell
$ cd wechaty

$ npm run ts-node example/ding-dong-bot.ts
```

If you prefer JavaScript version:

```shell
$ cd wechaty

$ npm run dist

$ node dist/example/ding-dong-bot.js
```

For `telegram-roger-bot`, you need an extra package `node-telegram-bot-api`:

```shell
$ npm install node-telegram-bot-api
```

That's it.