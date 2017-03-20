<img src="https://upload.wikimedia.org/wikipedia/commons/b/b4/Raspberry_Pi_3_Model_B.png" width="400px" />


moved to http://help.blynk.cc/hardware-and-libraries/node-js/how-to-install-nodejs-library-on-linux




## Autostart

To enable Blynk autostart for Pi, find ```/etc/rc.local``` file and add there:

```sh
node full_path_to_your_script.js <YourAuthToken> &
```

## Hints

### Autostart manager

For easier autostart management, use [node-autostart](https://www.npmjs.com/package/node-autostart)

```sh
sudo npm install -g node-autostart
```

### Run forever

```sh
npm install -g forever
```

### PiBakery

[PiBakery](http://www.pibakery.org/) allows you to pre-configure Raspberry Pi, while creating SD Card.

<img src="http://www.pibakery.org/img/blocks-on-workspace.png" width="400px" />

## Additional materials:

- [Instructables: Blynk on Javascript for Raspberry Pi, Intel Edison and others](http://www.instructables.com/id/Blynk-JavaScript-in-20-minutes-Raspberry-Pi-Edison)
- [Instructables: Use DHT11/DHT12 sensors with Raspberry Pi and Blynk](http://www.instructables.com/id/Raspberry-Pi-Nodejs-Blynk-App-DHT11DHT22AM2302/?ALLSTEPS)

## C++ installation (Wiring-Pi based, experts only!)

- [Blynk Community Topic: How-To Raspberry Pi](http://community.blynk.cc/t/howto-for-raspberry-pi/332)
- [Video tutorial - Setting up Blynk and Raspberry Pi](https://www.youtube.com/watch?v=iSG_8g6KyGE)
