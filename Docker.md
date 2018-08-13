[![Docker Pulls](https://img.shields.io/docker/pulls/zixia/wechaty.svg?maxAge=2592000)](https://hub.docker.com/r/zixia/wechaty/)
[![Docker Stars](https://img.shields.io/docker/stars/zixia/wechaty.svg?maxAge=2592000)](https://hub.docker.com/r/zixia/wechaty/)
[![Docker Layers](https://images.microbadger.com/badges/image/zixia/wechaty.svg)](https://microbadger.com/#/images/zixia/wechaty)

[![dockeri.co](http://dockeri.co/image/zixia/wechaty)](https://hub.docker.com/r/zixia/wechaty/)

Wechaty is fully dockerized. So it will be very easy to be used as a MicroService. 

## Getting Started with Docker

Getting Started Template for Docker Users: <https://github.com/Chatie/docker-wechaty-getting-started>

## Install Docker

Quick & easy install Docker via:

```shell
curl -sSL https://get.docker.com | sh
```

Or

```shell
wget -qO- https://get.docker.com/ | sh
```

Get to know more about Docker at: <https://www.docker.com/>

## Run

The best practice of using Wechaty Docker is like the following:

```bash
$ cat > mybot.js <<'EOF'
const { Wechaty } = require('wechaty')

Wechaty.instance() // Singleton
.on('scan', (qrcode, status) => console.log(`Scan QrCode to login: ${status}\n${qrcode}`))
.on('login',       user      => console.log(`User ${user} logined`))
.on('message',  message      => console.log(`Message: ${message}`))
.start()
EOF

$ function wechaty() {
  sudo docker run \
    -t -i --rm \
    -e WECHATY_LOG="$WECHATY_LOG" \
    -e WECHATY_PUPPET="$WECHATY_PUPPET" \
    -e WECHATY_TOKEN="$WECHATY_TOKEN" \
    --mount type=bind,source="$(pwd)",target=/bot \
    zixia/wechaty:latest \
    "$@"
}

$ wechaty mybot.js
```

see? death easy to use!

> You might want to confirm that you can download `zixia/wechaty` image successfully by run `sudo docker pull zixia/wechaty`, and this command is also able to help you upgrade the image to the latest version.

### Docker options explanation

1. `-t` : Allocate a pseudo-TTY
1. `-i` : Keep STDIN open even if not attached
1. `--rm` : Automatically remove the container when it exits
1. `-e WECHATY_LOG="$WECHATY_LOG"` : Pass the environment variable `WECHATY_LOG` into the container
1. `--volume="$(pwd)":/bot` : Bind current directory(`"$(pwd)"`) to '`/bot`' inside the container, by mounting the volume
1. `--name=wechaty` : Assign `wechaty` as the container name
1. `zixia/wechaty:latest` : Image name on docker hub, here's our [zixia/wechaty](https://hub.docker.com/r/zixia/wechaty) with `latest` version
1. `mybot.js` : File contains code wrote by you, should be placed in current directory `./`

* See Also: [Dockerize Wechaty for easy start #66](https://github.com/wechaty/wechaty/issues/66)

### Run Examples

There's many Wechaty ChatBot Examples in the `example` directory, and all of them are writen in TypeScript.

Run example ChatBot is as easy as run hello world example above, as long as you are using Docker:

```shell
$ cd example

$ wechaty media-file-bot.ts
```

Bravo!

### Run Wechaty as a Chatie

```bash
export WECHATY_TOKEN="your token here"

docker run -e WECHATY_TOKEN="$WECHATY_TOKEN" zixia/wechaty
```

`WECHATY_TOKEN` is required here, because you need this key to managing wechaty on the chatbot cloud manager: https://www.chatie.io

## Onbuild

Put this line(and only this line) to your `Dockerfile`:

```dockerfile
FROM zixia/wechaty:onbuild
````

This image makes building derivative images easier. For most use cases, creating
a `Dockerfile` in the base of your project directory with the line `FROM
zixia/wechaty:onbuild` will be enough to create a stand-alone image for your project.

1. The `onbuild` variant is really useful for "getting off the ground
running" (zero to Dockerized in a short period of time)
1. This `onbuild` variant will only install npm packages according to the
`package.json`
1. The npm installs devDependencies by default, which is undesirable if
you're building a production image. To avoid this pass NODE_ENV as a build
argument i.e. `docker build --build-arg NODE_ENV=production …`.

## Docker Intro

### How to Install Docker

* [Install Docker and run hello-world in 3 minutes](https://docs.docker.com/engine/getstarted/step_one/)

### Use Docker in China

There could be some issue like connection timeout or very slow when `docker pull` in China due to Internet Censorship by GFW.

If you have this kind of issue, you can use either DaoCloud accelerator or AliYun accelerator.

```shell
$ docker pull registry.docker-cn.com/zixia/wechaty
```

You can add "https://registry.docker-cn.com" to the registry-mirrors array in /etc/docker/daemon.json to pull from the China registry mirror by default.

```json
{
  "registry-mirrors": ["https://registry.docker-cn.com"]
}
```

Save the file and reload Docker for the change to take effect.

Learn more from: 

* [Use case: the China registry mirror](https://docs.docker.com/registry/recipes/mirror/#use-case-the-china-registry-mirror)
* [Docker 中国官方镜像加速](https://www.docker-cn.com/registry-mirror)

## Build

```bash
docker build -t wechaty .
```
