### `Cannot link executable` errors on running `launch_flowpilot.sh` 
You can in most cases, ignore these errors. If the app dosen't automatically launches, you can manually launch it. 

### Using SNPE on snapdragon phones
SNPE (Snapdragon Neural Processing Engine) can give a bit of performance boost and only works on snapdragon devices. Set `USE_SNPE="1"` in `launch_flowpilot.sh` to enable it. 

### Using GPU on Desktop 
Flowpilot uses OpenCL for gpu accelaration. It's recommended to enable gpu accelaration for smooth drives and prevent overheating. Check [this](https://support.zivid.com/en/v2.5/getting-started/software-installation/gpu/install-opencl-drivers-ubuntu.html) guide for installing OpenCL drivers for intel, nvidia and AMD GPUs. Now set `USE_GPU="1"` flag in `launch_flowpilot.sh`

### Panda is not being recognized by flowpilot on android. 
If you are using usb otg, try connecting panda to phone before connecting it to 12v supply from car. Make sure phone dosen't starts charging and retry.

### Charge phone and use panda at same time. 
Some phones will support this out of the box. If your phone dosent supports simultaneous otg charging, you'd need a usb hub with power delivery. Something like [this](https://www.croma.com/novoo-6-in-1-pro-usb-3-0-type-c-to-usb-3-0-multi-port-hub-1000w-pd-port-nvhubsg2u6pxl-rm-grey-/p/262776) has been tested and works.

### Registration shows invalid token. 
Just try again. We were not able to reproduce this issue. 

### Is my phone running flowpilot at acceptable rate/fps. 
If the green number on top right is less than 50 (ms), you are good to go. 

### How to improve performance ? 
Turn on airplane mode, shut down all background apps. 

### Best practices on calibration 
For intrinsic chessboard calibration, try to cover corners and move phone araound slowly. For extrinsic calibration, drive fast and straight. 
