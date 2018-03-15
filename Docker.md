[![Docker Pulls](https://img.shields.io/docker/pulls/zixia/wechaty.svg?maxAge=2592000)](https://hub.docker.com/r/zixia/wechaty/)
[![Docker Stars](https://img.shields.io/docker/stars/zixia/wechaty.svg?maxAge=2592000)](https://hub.docker.com/r/zixia/wechaty/)
[![Docker Layers](https://images.microbadger.com/badges/image/zixia/wechaty.svg)](https://microbadger.com/#/images/zixia/wechaty)

[![dockeri.co](http://dockeri.co/image/zixia/wechaty)](https://hub.docker.com/r/zixia/wechaty/)

Wechaty is fully dockerized. So it will be very easy to be used as a MicroService. 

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
.on('scan', (url, code) => console.log(`Scan QrCode to login: ${code}\n${url}`))
.on('login',       user => console.log(`User ${user} logined`))
.on('message',  message => console.log(`Message: ${message}`))
.start()
EOF

$ function wechaty() {
  sudo docker run \
    -t -i --rm \
    -e WECHATY_LOG="$WECHATY_LOG" \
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

There could be some issue when `docker pull` in China due to Internet Censorship by GFW.

If you have this kind of issue, you can use either DaoCloud accelerator or AliYun accelerator.

#### 0. Docker-CN

You can add "https://registry.docker-cn.com" to the registry-mirrors array in /etc/docker/daemon.json to pull from the China registry mirror by default.

```json
{
  "registry-mirrors": ["https://registry.docker-cn.com"]
}
```

Save the file and reload Docker for the change to take effect.

See more at https://docs.docker.com/registry/recipes/mirror/#use-case-the-china-registry-mirror

#### 1.DaoCloud

Visit [daocloud website](https://www.daocloud.io/mirror "daocloud website") to get your own `accelerator address`  for free, mine is `http://9cb0fcd8.m.daocloud.io`

##### Linux
Add --registry-mirror in your docker config files(/etc/default/docker).     
It works on `Ubuntu14.04`、`Debian`、`CentOS6` 、`CentOS7`、`Fedora`、`Arch Linux`、`openSUSE Leap 42.1`
```shell
curl -sSL https://get.daocloud.io/daotools/set_mirror.sh | sh -s <your accelerator address>
```
Visit [DaoCloud Doc](http://guide.daocloud.io/dcs/daocloud-9153151.html "DaoCloud Doc") to learn more about it.

##### Mac   
* Open Docker: Preferences->Advanced
* Add `accelerator address` in Registry mirrors
* Click `Apply & Restart` to restart docker

##### Windows   
* Open Docker
* Modify `Docker Daemon` json data, add  `accelerator address` into `registry-mirrors` array
* Click `Apply ` to restart docker

#### 2.AliYun accelerator
It is said AliYun accelerator is faster than DaoCloud, you can choose what you like.

Visit [Aliyun](https://cr.console.aliyun.com/?spm=5176.100239.blogcont29941.12.yr77O6#/accelerator "Aliyun") to get your  `accelerator address`  for free , mine is `https://a99rc2b4.mirror.aliyuncs.com`

##### Ubuntu   
Ubuntu 12.04 14.04, Docker version over 1.9
``` shell
echo "DOCKER_OPTS=\"\$DOCKER_OPTS --registry-mirror=<accelerator address>\"" | sudo tee -a /etc/default/docker
sudo service docker restart
```
Ubuntu 15.04 16.04，Docker version over 1.9
```shell
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/mirror.conf <<-'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/docker daemon -H fd:// --registry-mirror=<accelerator address>
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

##### CentOs   
CenOS version over 7, Docker version over 1.9
```bash
sudo cp -n /lib/systemd/system/docker.service /etc/systemd/system/docker.service
sudo sed -i "s|ExecStart=/usr/bin/docker daemon|ExecStart=/usr/bin/docker daemon --registry-mirror=<accelerator address>|g" /etc/systemd/system/docker.service
sudo systemctl daemon-reload
sudo service docker restart
```

##### Windows && Mac   

* Open Docker：Preferences->Advanced
* Add `registry.mirrors.aliyuncs.com` in Insecure registries
* Add `accelerator address` in Registry mirrors
* Restart docker

## Ship

Easy use Wechaty via Container as a Service

* [Arukas Cloud](https://arukas.io/en/) - Hosting Docker Containers(Currently in Beta, provide up to 10 **free containers**)
* [Docker Cloud](https://cloud.docker.com/) - Docker Cloud is a hosted service that provides a Registry with the build and testing facilities for Dockerized application images, tools to help you set up and manage your host infrastructure, and deployment features to help you automate deploying your images to your infrastructure.
* [Dao Cloud](https://www.daocloud.io/) - 容器云平台

## Build

```bash
docker build -t wechaty .
```
