[![Linux/Mac Build Status](https://img.shields.io/travis/wechaty/wechaty.svg?label=Linux/Mac)](https://travis-ci.org/wechaty/wechaty) [![Win32 Build status](https://img.shields.io/appveyor/ci/wechaty/wechaty/master.svg?label=Windows)](https://ci.appveyor.com/project/wechaty/wechaty) [![Docker CircleCI](https://img.shields.io/circleci/project/github/wechaty/wechaty.svg?label=Docker)](https://circleci.com/gh/wechaty/wechaty)

[![Known Vulnerabilities](https://snyk.io/test/github/wechaty/wechaty/badge.svg)](https://snyk.io/test/github/wechaty/wechaty) [![Coverage Status](https://coveralls.io/repos/github/wechaty/wechaty/badge.svg?branch=master)](https://coveralls.io/github/wechaty/wechaty?branch=master) [![Code Climate](https://codeclimate.com/github/wechaty/wechaty/badges/gpa.svg)](https://codeclimate.com/github/wechaty/wechaty) [![Issue Count](https://codeclimate.com/github/wechaty/wechaty/badges/issue_count.svg)](https://codeclimate.com/github/wechaty/wechaty) [![Test Coverage](https://codeclimate.com/github/wechaty/wechaty/badges/coverage.svg)](https://codeclimate.com/github/wechaty/wechaty/coverage)

Wechaty use ~~[TAP protocol](http://testanything.org/)~~ [AVA](https://github.com/avajs/ava) to test itself ~~by [tap](http://www.node-tap.org/)~~.

If you want to run `npm test` on a Linux server, you will have to setup a Xvfb to run Chrome as headless. How to setup Xvfb will not be covered here, because it's complicated. Using [[Docker|Docker]] will be recommended.

## Mac
### Install
``` shell
npm config set progress=false
brew update
brew cleanup
brew cask cleanup
brew uninstall --force brew-cask; brew update
brew cask install --force google-chrome
brew install shellcheck
npm --progress false --loglevel warn install
```

### Run
```shell
git clone git@github.com:wechaty/wechaty.git
cd wechaty
npm install

npm run lint
npm run dist

WECHATY_LOG="$WECHATY_LOG"
npm run nycava
```

## Linux
### Install
```shell
npm config set progress=false
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome*.deb
npm --progress false --loglevel warn install
```

### Run
```shell
git clone git@github.com:wechaty/wechaty.git
cd wechaty
npm install

npm run lint
npm run dist

WECHATY_LOG="$WECHATY_LOG"
npm run test:phantomjs
npm run test:chrome
```

## Notice:  
1. Each time you rerun the unit test, remeber to run `npm dist` to recomplie typescript, or you cannot test the latest version.
2. You can pass variable  to $WECHATY_LOG with `silly`, `verbose`, `info`, `warn`, `error`. We recommend  `silly` and `verbose`. Click [WECHATY_LOG](https://github.com/wechaty/wechaty/wiki/Log "`WECHATY_LOG`") to learn more about it.
3. You can change the specific  file to test via change the `scripts` in `package.json`, change `dist/{src,test}/**/*.spec.js` as you want. Test command as follows:

```shell
WECHATY_HEAD=chrome nyc ava --serial --fail-fast --verbose --timeout=3m \"dist/{src,test}/**/*.spec.js\"

cross-env LC_ALL=C WECHATY_HEAD=phantomjs ava --verbose --fail-fast --serial --timeout=3m \"dist/{src,test}/**/*.spec.js\"

cross-env LC_ALL=C WECHATY_HEAD=chrome ava --serial --fail-fast --verbose --timeout=3m \"dist/{src,test}/**/*.spec.js\" 
```

## See more about:
* [Details about unit testing](https://github.com/wechaty/wechaty/tree/master/test)
* Know more about TAP: [Why I use Tape Instead of Mocha & So Should You](https://medium.com/javascript-scene/why-i-use-tape-instead-of-mocha-so-should-you-6aa105d8eaf4)
* [Log](https://github.com/wechaty/wechaty/wiki/Log)
* [Debug](https://github.com/wechaty/wechaty/wiki/Debug)

## Links

1. [Using proxyquire to mock dependencies for unit tests with ES6 Modules](http://stackoverflow.com/a/39258017/1123955)