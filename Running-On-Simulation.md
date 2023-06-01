
<img src="https://github.com/flowdriveai/flowpilot/assets/42907308/e706d0cf-6846-444d-8941-4c7c9df4ec95"  width="700">

**Note:** while flowpilot dosen't requires very high system requirements, CARLA is very resource intensive and running both of them in parallel will sometimes cause crashes due to high memory usage. Try this only if you have atleast a good gpu. GTX 1050 gpu is verified to work ok with this, less powerful gpus will also most probably work. 

## Following steps will help you get carla simulation - flowpilot integration up and running:
 - Install flowpilot desktop. Follow [this guide](https://github.com/flowdriveai/flowpilot/wiki/Installation). 
 - Tested on carla 0.9.12. Download binary from [here](https://github.com/carla-simulator/carla/releases/tag/0.9.12).
 - Download [carla-py](https://drive.google.com/file/d/1XlpYjf698_9eJ4cCGZLIwReXj4QM_Ysb/view?usp=sharing), unzip and install with `pip install -e carla-py`. Make sure you are in the flowpilot env.
 - It is recommended to run flowpilot with gpu accelaration because carla has high system requirements. 
 - In launch sctipt, comment out or remove the `ROAD_CAMERA_SOURCE` variable to allow flowpilot to accept video from external camera source (carla in this case).
 - Uncomment the `export FINGERPRINT="HONDA CIVIC 2016"` line in lanuch script. We emulate the HONDA CIVIC 2016 car for simulation.
 - Set dummy parameters using `python scripts/dummy_params.py`.
 - start carla simulation using `./CarlaUE4.sh -RenderOffScreen`
 - In one terminal, launch flowpilot and in other, launch `python tool/sim/bridge.py`
 - Once everything initializes, you can engage flowpilot to drive the car using combination of `1` (cruise up) or `2` (cruise down) keys. You can override the car using `WASD` and drive around manually. You can use `i` key to toggle ignition.