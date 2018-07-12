[![Linux/Mac Build Status](https://img.shields.io/travis/Chatie/wechaty.svg?label=Linux/Mac)](https://travis-ci.com/Chatie/wechaty) 
[![Win32 Build Status](https://img.shields.io/appveyor/ci/Chatie/wechaty/master.svg?label=Windows)](https://ci.appveyor.com/project/Chatie/wechaty) 
[![Docker Build Status](https://img.shields.io/shippable/5aaf8667ec373f17004dcb66.svg?label=Docker&color=brightgreen)](https://app.shippable.com/github/Chatie/wechaty)

[![Known Vulnerabilities](https://snyk.io/test/github/Chatie/wechaty/badge.svg)](https://snyk.io/test/github/Chatie/wechaty) [![Coverage Status](https://coveralls.io/repos/github/Chatie/wechaty/badge.svg?branch=master)](https://coveralls.io/github/Chatie/wechaty?branch=master) [![Code Climate](https://codeclimate.com/github/Chatie/wechaty/badges/gpa.svg)](https://codeclimate.com/github/Chatie/wechaty) [![Issue Count](https://codeclimate.com/github/Chatie/wechaty/badges/issue_count.svg)](https://codeclimate.com/github/Chatie/wechaty) [![Test Coverage](https://codeclimate.com/github/Chatie/wechaty/badges/coverage.svg)](https://codeclimate.com/github/Chatie/wechaty/coverage)

Wechaty use ~~[TAP protocol](http://testanything.org/)~~ ~~[AVA](https://github.com/avajs/ava)~~ [BlueTape](https://www.npmjs.com/package/blue-tape) to test itself ~~by [tap](http://www.node-tap.org/)~~.

## Mac
### Install
``` shell
brew update
brew cleanup
brew cask cleanup
brew uninstall --force brew-cask; brew update
brew install shellcheck
npm install
```

### Run
```shell
git clone git@github.com:chatie/wechaty.git
cd wechaty
npm install

WECHATY_LOG="$WECHATY_LOG" npm test
```

## Linux

### Run
```shell
git clone git@github.com:chatie/wechaty.git
cd wechaty
npm install

npm run lint
npm run dist

WECHATY_LOG="$WECHATY_LOG" npm test
```

## Notice:  
1. You can pass the variable to $WECHATY_LOG with `silly`, `verbose`, `info`, `warn`, `error`. We recommend  `silly` and `verbose`. Click [WECHATY_LOG](https://github.com/chatie/wechaty/wiki/Log "`WECHATY_LOG`") to learn more about it.

## See more about:
* [Details about unit testing](https://github.com/wechaty/wechaty/tree/master/test)
* Know more about TAP: [Why I use Tape Instead of Mocha & So Should You](https://medium.com/javascript-scene/why-i-use-tape-instead-of-mocha-so-should-you-6aa105d8eaf4)
* [Log](https://github.com/wechaty/wechaty/wiki/Log)
* [Debug](https://github.com/wechaty/wechaty/wiki/Debug)