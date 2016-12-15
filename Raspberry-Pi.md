<img src="https://upload.wikimedia.org/wikipedia/commons/b/b4/Raspberry_Pi_3_Model_B.png" width="400px" />

## Getting Started
1. Connect your Raspberry Pi to the Internet and open it's console.
2. Install Node.js on your Raspberry Pi.  
   Add repositories:

	```sh
	curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
	```

   Install it:

	```sh
	sudo apt-get update && sudo apt-get upgrade
	sudo apt-get install -y nodejs
	```

3. Download and build Blynk JS library using npm:

	```sh
	sudo apt-get install build-essential
	sudo npm install -g npm
	sudo npm install -g onoff
	sudo npm install -g blynk-library
	```

4. Run Blynk test script (put your auth token):

	```sh
	blynk-client.js 715f************************aa8e
	```

5. You can write our own script based on [examples](https://github.com/vshymanskyy/blynk-library-js/tree/master/examples)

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
