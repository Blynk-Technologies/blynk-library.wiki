## Bluetooth 2.0 SPP vs Bluetooth 4.0 LE

<img src="http://mikrocontroller-praxis.de/media/images/popup/hm-10b.jpg" width=300 />

Bluetooth 4.0 (Smart, Low-Energy) modules are supported on both iOS and Android.  
Bluetooth 2.0,3.0 (Classic, Serial Port Profile) modules are supported only on Android.

## Getting started

1. When adding new hardware project, select Bluetooth or BLE connection method
1. Add "BLE" (for BTLE) or "Bluetooth" (for SPP) widget
1. In widget settings, click ```Connect``` button  
   It should say "connected"
1. Run your project

## Limitations

* Home-screen widgets are not usable for Bluetooth projects
* Some widgets are not working with Bluetooth:
  * RTC (will be enabled later)
  * History Graph
  * Bridge
  * Eventor
  * WebHook
  * Twitter, Notification, Email

## Troubleshooting

If "BLE" or "Bluetooth" widgets are not shown, it means your smartphone doesn't support it (be sure to enable Bluetooth).  

If it doesn't get connected:
* Restart your phone and retry
* Try using original examples of your hardware/library providers - maybe the problem is in hardware/wiring
