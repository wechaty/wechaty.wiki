[![Docker Pulls](https://img.shields.io/docker/pulls/zixia/wechaty.svg?maxAge=2592000)](https://hub.docker.com/r/zixia/wechaty/)
[![Docker Stars](https://img.shields.io/docker/stars/zixia/wechaty.svg?maxAge=2592000)](https://hub.docker.com/r/zixia/wechaty/)
[![Docker Layers](https://images.microbadger.com/badges/image/zixia/wechaty.svg)](https://microbadger.com/#/images/zixia/wechaty)

[![dockeri.co](http://dockeri.co/image/zixia/wechaty)](https://hub.docker.com/r/zixia/wechaty/)

Wechaty is fully dockerized. So it will be very easy to be used as a MicroService. 

### Run

------------



The best practice of using Wechaty Docker is like the following:

```bash
$ cat > mybot.js
const { Wechaty } = require('wechaty')

Wechaty.instance() // Singleton
.on('scan', (url, code) => console.log(`Scan QrCode to login: ${code}\n${url}`))
.on('login',       user => console.log(`User ${user} logined`))
.on('message',  message => console.log(`Message: ${message}`))
.init()
^D

$ function wechaty() {
  docker run \
    -t -i --rm \
    -e WECHATY_LOG="$WECHATY_LOG" \
    --volume="$(pwd)":/bot \
    --name=wechaty \
    zixia/wechaty:latest \
    "$@"
}

$ wechaty mybot.js
```bash

see? death easy to use!

#### Docker options explanation

1. `-t` : Allocate a pseudo-TTY
1. `-i` : Keep STDIN open even if not attached
1. `--rm` : Automatically remove the container when it exits
1. `-e WECHATY_LOG="$WECHATY_LOG"` : Pass the environment variable `WECHATY_LOG` into the container
1. `--volume="$(pwd)":/bot` : Bind current directory(`"$(pwd)"`) to '`/bot`' inside the container, by mounting the volume
1. `--name=wechaty` : Assign `wechaty` as the container name
1. `zixia/wechaty:latest` : Image name on docker hub, here's our [zixia/wechaty](https://hub.docker.com/r/zixia/wechaty) with `latest` version
1. `mybot.js` : File contains code wrote by you, should be placed in current directory `./`

* Work Log: [Dockerize Wechaty for easy start #66](https://github.com/wechaty/wechaty/issues/66)

Notice:

1. Pay attention for the operation of 'alias wechaty', you shouldn't print extra space or line breaks, or it may cause unexpected errors.
2. This `alias` command does not work properly under mac os, need to put all args into one line. it seems bash of mac is not support continue commands `\` in `alias`. (to be fixed)

### Run Examples

------------



There's many Wechaty ChatBot Examples in the `example` directory, and all of them are writen in TypeScript.

Run example ChatBot is as easy as run hello world example above, as long as you are using Docker:

```shell
$ cd example

$ wechaty media-file-bot.ts
```

Bravo!


#### Run Wechaty as a Chatie

```bash
export TOKEN="your token here"

docker run -e WECHATY_TOKEN="$TOKEN" wechaty/wechaty
```

`WECHATY_TOKEN` is required here, because you need this key to managing wechaty on the chatbot cloud manager: https://www.wechaty.io

### How to Install Docker

-----------------------------
* [Install Docker and run hello-world in 3 minutes](https://docs.docker.com/engine/getstarted/step_one/)

### Use Docker in China
----
There could be some issue when `docker pull` in China due to Internet Censorship by GFW.

If you have this kind of issue, you can use either DaoCloud accelerator or AliYun accelerator.

### 1.DaoCloud

You can login [daocloud website](https://www.daocloud.io/mirror "daocloud website") to get your own `accelerator address`  for free , mine is `http://9cb0fcd8.m.daocloud.io`

#### Linux
Try following scripts to add --registry-mirror in your docker config files(/etc/default/docker). It works on `Ubuntu14.04`、`Debian`、`CentOS6` 、`CentOS7`、`Fedora`、`Arch Linux`、`openSUSE Leap 42.1`
```bash
curl -sSL https://get.daocloud.io/daotools/set_mirror.sh | sh -s http://9cb0fcd8.m.daocloud.io
```
You should user your own accelerator address instead of  `http://9cb0fcd8.m.daocloud.io`
Learn more about it or config manually, visit [DaoCloud Doc](http://guide.daocloud.io/dcs/daocloud-9153151.html "DaoCloud Doc")

#### Mac

Click docker icon, choose `Preferences`, then choose `Advanced`, under `Registry mirrors`,
add your `accelerator address`.

Then click `Apply & Restart`

#### Windows

Click docker icon , modify `Docker Daemon` json data, add your `accelerator address` into `registry-mirrors` array.

Then click `Apply`

### 2.AliYun accelerator
It is said AliYun accelerator is faster then DaoCloud, you can choose what you like.

You can login [Aliyun](https://cr.console.aliyun.com/?spm=5176.100239.blogcont29941.12.yr77O6#/accelerator "Aliyun") to get your own `accelerator address`  for free , mine is `https://a99rc2b4.mirror.aliyuncs.com`

#### Ubuntu
Ubuntu 12.04 14.04, Docker version over 1.9
``` bash
echo "DOCKER_OPTS=\"\$DOCKER_OPTS --registry-mirror=https://a99rc2b4.mirror.aliyuncs.com\"" | sudo tee -a /etc/default/docker
sudo service docker restart
```
Ubuntu 15.04 16.04，Docker version over 1.9
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/mirror.conf <<-'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/docker daemon -H fd:// --registry-mirror=https://a99rc2b4.mirror.aliyuncs.com
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

You should user your own accelerator address instead of `https://a99rc2b4.mirror.aliyuncs.com`

#### CentOs
CenOS version over 7, Docker version over 1.9
```bash
sudo cp -n /lib/systemd/system/docker.service /etc/systemd/system/docker.service
sudo sed -i "s|ExecStart=/usr/bin/docker daemon|ExecStart=/usr/bin/docker daemon --registry-mirror=https://a99rc2b4.mirror.aliyuncs.com|g" /etc/systemd/system/docker.service
sudo systemctl daemon-reload
sudo service docker restar
```

You should user your own accelerator address instead of `https://a99rc2b4.mirror.aliyuncs.com`

#### Windows && Mac
create a linux virtual machine with Docker, and set machine name default, then config Docker accelerator address:
```bash
docker-machine create --engine-registry-mirror=https://a99rc2b4.mirror.aliyuncs.com -d virtualbox default
```
Check the env and config to local, then use Docker client to visit Docker service
``` bash
docker-machine env default
eval "$(docker-machine env default)"
docker info
```

You should user your own accelerator address instead of `https://a99rc2b4.mirror.aliyuncs.com`

### Ship
---
Easy use Wechaty via Container as a Service

* [Arukas Cloud](https://arukas.io/en/) - Hosting Docker Containers(Currently in Beta, provide up to 10 **free containers**)
* [Docker Cloud](https://cloud.docker.com/) - Docker Cloud is a hosted service that provides a Registry with the build and testing facilities for Dockerized application images, tools to help you set up and manage your host infrastructure, and deployment features to help you automate deploying your images to your infrastructure.
* [Dao Cloud](https://www.daocloud.io/) - 容器云平台

### Build
---
```bash
docker build -t wechaty .
```
