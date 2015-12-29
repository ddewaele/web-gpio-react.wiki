When attempting to install the package on the Raspberry PI Zero, you'll encounter the following error

```
sudo npm install https://github.com/ddewaele/web-gpio-react#0.0.1 -g
npm ERR! not a package /tmp/npm-19316-aqC-8U85/github.com/ddewaele/web-gpio-react
npm ERR! Error: ENOENT, open '/tmp/npm-19316-aqC-8U85/github.com/ddewaele/web-gpio-react-unpack/package.json'
npm ERR! If you need help, you may report this *entire* log,
npm ERR! including the npm and node versions, at:
npm ERR!     <http://github.com/npm/npm/issues>

npm ERR! System Linux 4.1.13+
npm ERR! command "/usr/bin/nodejs" "/usr/bin/npm" "install" "https://github.com/ddewaele/web-gpio-react#0.0.1" "-g"
npm ERR! cwd /home/pi
npm ERR! node -v v0.10.29
npm ERR! npm -v 1.4.21
npm ERR! path /tmp/npm-19316-aqC-8U85/github.com/ddewaele/web-gpio-react-unpack/package.json
npm ERR! code ENOENT
npm ERR! errno 34
npm ERR! 
npm ERR! Additional logging details can be found in:
npm ERR!     /home/pi/npm-debug.log
npm ERR! not ok code 0
```

This is because you're running an old version of node.
```
pi@raspberrypi:~ $ node -v
v0.10.29
```

The procedure to download and install the latest version of NodeJS is this:
```
pi@raspberrypi:~ $ wget http://node-arm.herokuapp.com/node_latest_armhf.deb
pi@raspberrypi:~ $ sudo dpkg -i node_latest_armhf.deb
```

However this will fail as it will conflict with the existing ```nodejs-legacy``` package

```
sudo dpkg -i node_latest_armhf.deb
Selecting previously unselected package node.
dpkg: regarding node_latest_armhf.deb containing node:
 nodejs-legacy conflicts with node
  node (version 4.2.1-1) is to be installed.
  node provides node and is to be installed.

dpkg: error processing archive node_latest_armhf.deb (--install):
 conflicting packages - not installing node
Errors were encountered while processing:
 node_latest_armhf.deb
```

After removing the legacy package the node installation will run fine.

```
pi@raspberrypi:~ $ sudo apt-get remove nodejs-legacy
```
