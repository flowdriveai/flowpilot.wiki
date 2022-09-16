# Basic setup for desktop ubuntu

```bash
# setup jdk and anndroid sdk. requires java 11
sudo apt install openjdk-11-jdk
wget https://dl.google.com/android/repository/commandlinetools-linux-8092744_latest.zip
unzip commandlinetools-linux-8092744_latest.zip
mkdir -p ~/Android/Sdk/cmdline-tools/latest
mv cmdline-tools/* ~/Android/Sdk/cmdline-tools/latest/
rm -rf cmdline-tools
sdkmanager --install "platform-tools"
sdkmanager --install "build-tools;32.0.0"
```

# Basic setup for android:
- Install termux app from fdroid on android. [Download link](https://f-droid.org/repo/com.termux_118.apk)
open termux.

- (Optional) SSH into device for a better experience. In termux shell, type:
    ```bash
    # Install openSSH
    pkg upgrade
    pkg install openssh

    # Setup a password
    passwd

    # get your usersname
    whoami

    # find your ip
    pkg install net-tools
    ifconfig 

    # Start ssh server in termux 
    sshd

    # Now from your desktop, you can run to ssh into your device.
    ssh -p 8022 username@ip-addr
    ``` 

- Setup ubuntu proot in termux
    ```bash
    termux-setup-storage
    pkg install proot-distro
    proot-distro install ubuntu
    ```

- Now finally login to proot
    ```bash
    proot-distro login ubuntu
    apt update
    ```

**Note: going further, all commands in termux are now assumed to be run in proot. make sure to run `proot-distro login ubuntu` every-time you start or ssh into termux**

- Install fake sudo (this dosen't allow any root access and is only for compatability with desktop scripts.)
`apt install sudo`


- Install APK from desktop. Enable USB debugging from developer options in android, connect to pc via USB, then install flow-pilot apk by running this command on desktop.
`./gradlew installDebug`

**Note: Installing release build apk is much more performant and recommended if you intend to go on-road. To build release version, run `./gradlew assembleRelease`. Then you would need to sign the generated apk to install it.**
    
# Installation (for both android proot and desktop):
  
 - get flow-pilot
    ```bash
    apt install git
    cd ~/
    git clone https://gitlab.com/selfdrive/flow-pilot.git
    cd flow-pilot
    git submodule update --init
    ```

 - workaraound for using pip on termux proot.
   ```bash
   echo "export ANDROID_DATA=''" >> ~/.bashrc
   source ~/.bashrc
   ```

 - Install python3.9 and set as default
    ```bash
    sudo apt update
    sudo apt install software-properties-common

    sudo add-apt-repository ppa:deadsnakes/ppa # may error out on debian. no worries.
    sudo apt install python3.9 python3.9-dev python3.9-distutils 

    sudo apt install python-is-python3 python3-pip
    sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.9 1
    sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 1
    
    ### VERY IMPORTANT: ### 

    # make sure `python -V` and `pip -V` returns python version 3.9.x
    #
    # It might be possible that after following the commands given above, `python -V`
    # still does not return 3.9.x. In that case, execute another shell or just logout and login again.
    ```
- (optional if you want to install in virtual env. ONLY SUGGESTED FOR DESKTOP)
    ```bash
    pip install pipenv
    pipenv shell
    ```

 - get dependencies
   `./get_dependencies.sh`

 - setup dummy parameters for testing on Desktop
    `python tools/dummy_params.py`
    
 - Build
    ```bash
    pip install -e . -v
    scons
    ```
## Panda

Panda can be attatched to phone using usb-otg cable and can work with or without root. **The phones that dont support ACA OTG host mode will require a 2-line kernel mod to enable simultaneous charging and host mode.**
If your phone dosent support this, your phone can either charge, or access panda one at a time but not both. In this case, just connect USB-A to panda in the very last. This will not charge the phone and now you can access panda. Make sure `termux-usb -l` is showing up the panda.  

## if using a non-rooted phone: 
You'd need to install [termux-api](https://f-droid.org/en/packages/com.termux.api/) on phone.

then
```
pkg install termux-api
termux-api-start

# now connect panda and make sure following command get detects a usb.
termux-usb -l
```

### Limitations when using non-rooted phone: 
 - You cannot flash panda from phone directly, you'd need to fetch this [panda repo](https://github.com/MankaranSingh/panda) on a device with root and usb access, build it and run `./board/flash.sh`.
 
 - You'd need to grant usb access permisson from a pop-up box that opens up everytime you reconnect panda and run flow-pilot.

 Panda hasn't been tested currently on phones with root access. Please report any errors on discord. Don't forget to run `git pull`, `scons`, `pip install -e .` (all in flowpilot-root), and install apk's release build.

## Testing:

You may adjust params in `dummy_params.py` in `./scripts` and run the script.
You can use `dummy_publishers.py` in `./scripts` to run a dummy canbus, panda and driver monitoring to run controlsd.

Launch flowpilot with `./launch_flowpilot.sh` on both android and desktop.

