## What is F3

F3 is the flowpilot mode that runs all the latest openpilot versions including it's latest vision models and supports features like stopping at redlights, taking 90 degree turns, navigation, etc.

<img src="https://user-images.githubusercontent.com/42907308/236691548-d2e196f4-beae-45bd-ad81-973ec8d19ec6.png"  width="700">

F3 **requires wide camera angle stream** to perform best. It is also more computationally heavy so you would require more powerful devices to run f3. 

You can enble `F3` by enabling the toggle in setting.

<img src="https://user-images.githubusercontent.com/42907308/236692771-69b21c17-0567-411e-80ca-71e3d5335776.png"  width="700">

**This requires full reboot of the app including termux side**

## The Problem

Most android smart phones now days come with wide angle lens cameras. But the problem is, they don't allow third party apps to to access these camera at all. The flowpilot F3 requires wide angle camera stream for it to be usable. This wiki will show you some hacks to get access to other cameras in flowpilot app. 

Mostly, we have noticed that Xiaomi, OnePlus phones require this hack. For Samsung, google phones, the camera are ususally accessible without this hack.

## Enable access to wide angle cam for flowpilot (Requires Root)

- Flash [this magisk module](https://github.com/Magisk-Modules-Repo/MagiskHidePropsConf/releases) on your phone.
- Open root shell (can be done via termux or adb) type `su` in terminal to get root terminal
- In root terminal, do `props vendor.camera.aux.packagelist net.sourceforge.opencamera,ai.flow.android`
- Set all options to default and reboot your device.
- open root shell again and check output of `getprop vendor.camera.aux.packagelist`, make sure its `net.sourceforge.opencamera,ai.flow.android` and check for any typos. 

The flowpilot app should now be able to access the wide angle camera. 

<img src="https://user-images.githubusercontent.com/42907308/236691390-09d7edad-6ae2-4340-b754-9d0d4951f0e3.png"  width="700">

pc: paperboypaddy

## Is flowpilot crashing or stuck at loading or still opening wrong camera after enabling f3 ?

Sometimes, the vendor puts in wrong camera characteristics. Flowpilot internally checks these characteristics to determine the camera with lowest focal length. If these charachteristics are wrong or empty, flowpilot cannot determine which camera is wide angled and can end up choosing wrong camera. 

In that case, Download the [Open Camera](https://play.google.com/store/apps/details?id=net.sourceforge.opencamera) app from playstore, Open the app and see if it has access to other cameras. cycle through camera, if opencamera still cannot access the wide angle cam even after the patch, you could be out of luck. This happens in some devices. 

<img src="https://user-images.githubusercontent.com/42907308/236692149-ce710fb2-7b32-4ecf-b266-ada3ca362eca.png"  width="200">

Cycle through cameras and note the correct camera ID for the wide angle camera. Now open a python shell and type.

```
python
from common.params import Params
Params().put("WideCameraID", "2")
```


If you experience a crash and want to switch back to f2, log into your flowpilot env terminal 
```
python
>>> from common.params import Params
>>> Params().put_bool("F3", False)
```



