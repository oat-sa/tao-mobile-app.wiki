#### Quick Setup

1. You need the last version of [node.js](https://nodejs.org/en/) (>=9.8.0).
2. Clone this repository :
```sh
git clone  https://github.com/oat-sa/tao-mobile-app.git
```
3. Install the dependencies
```sh
npm i
```
4. Link an installed version of TAO, for now, target the develop version
```sh
npm run tao:symlink /path/to/the/root/of/your/package-tao
```
5. Update the configuration file `src/js/config.js`, especially the value of the sync endpoint
```
'app/service/authentication' : {
    syncManager : {
        endpoint : 'http://192.168.1.36/taoSync/HandShake/index',
    }
}

```
Please note this endpoint should link to an installed TAO, configured as [central sync endpoint](#central-sync-endpoint). If you test on a real device, don't forget the endpoint to be accessible through your LAN/WAN.
By default the app is configured to use [testing central server](http://spielplatz.taocloud.org/app-central-sync).

5. You start the test server

```sh
npm start
```

6. OR run the development mode (watch mode for sass and js)

```sh
npm run dev
```

7. Open Chrome(ium) at the address indicated in CLI.

Please note, the local development is better using WebKit based browsers, because phonegap injects some specific services.

8. You can also run it in a real device, by installing [the developer app](http://docs.phonegap.com/getting-started/2-install-mobile-app/) and opening the same address (_PRO TIP_ : you should be on the same network...).

#### Set up a TAO central sync endpoint
<a name="central-sync-endpoint"></a>

 - Install a recent (>= sprint-75) version of TAO with the extensions `taoSync` and `taoOAuth`.
 - Once installed, create a user with the role `Sync Manager`
 - Run the script `php index.php '\oat\taoSync\scripts\tool\RegisterHandShakeAuthAdapter'`
 - Do not forget to change the value of the endpoint in the app config file `src/js/config.js`

#### Debug

##### From the development server

You can debug using the Chrome Dev Tools, but on a device running the development application, you have no other option than running a remote debugger.
One of them that works more or less is [Vorlon.js](http://www.vorlonjs.io/)

##### From a built app

See http://docs.phonegap.com/phonegap-build/tools/debugging/

 - For Android use remote debugging from the Chrome Dev Tools
 - For iOS use remote debugging from Safari

### FAQ

> There are errors in the console about `socket.io`, is it expected ?

Expected, no but this has no impact on the development, the package `connect-phonegap` injects `socket.io` and expect it to be exported globally, but wbecause we setup an `AMD` loader, this make `socket.io` loaded in an anonymous `define`. You can either ignore it or fix the dependency locally if it annoys you, waiting for a propert fix.
See https://github.com/phonegap/phonegap-cli/issues/596

> A popup says `[ERROR] Error initializing Cordova: Missing Command Error`

Also very weird, but if you close the DevTools and restart the server the error will disappear.
See https://github.com/phonegap/phonegap-cli/issues/770

> Running the development server with a self signed certificate

For now we need to manually set `secure : false` in the proxy options of `node_modules/connect-phonegap/lib/middleware/proxy.js` when using the dev server (`npm run dev`). For a bundled app, the build should be configured with the development flag.
