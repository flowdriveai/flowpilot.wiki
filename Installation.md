# Installation
Flowpilot can be installed either on an android phone (non-rooted or rooted) or a desktop pc with Ubuntu 20.04+. 
In case of any issues, please report them in #installation-help channel of flowpilot [discord](https://discord.com/invite/APJaQR9nhz).

# Installation for android:

Setting up flowpilot will require you to have access to a desktop computer with linux/windows installed on it and a snapdragon based android phone. Installation consists of three parts:
 - Part 1: Setting up the the flowpilot environment in termux app.
 - Part 2: Installing the core flowpilot apk on your phone.
 - Part 3: Setting up panda.

## Part 1 (Setting up termux)
- Install termux app from fdroid on android. [download](https://f-droid.org/repo/com.termux_118.apk) and open termux.
- Download and install [termux-api](https://f-droid.org/repo/com.termux.api_51.apk).
- If further `pkg` commands error out: first make sure that date-time on your device is set correctly, secondly, try switching to a different termux repo by using `termux-change-repo` command. 

- (Optional) SSH into device for a better experience. In termux shell, type. SSH will allow you to type commands on a desktop machine and execute them on your phone which is more convinient than typing commands on phone.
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

    # Now install openSSH on your desktop and ssh into your phone. 
    ssh -p 8022 username@ip-addr
    ``` 
- Grant storage permissions
    ```bash
    termux-setup-storage
    ```
- Setup ubuntu proot in termux
    ```bash 
    pkg upgrade
    pkg install proot-distro termux-api
    proot-distro install ubuntu
    ```
- Make proot default
    ```bash
    echo 'termux-wake-lock' >> ~/.bashrc
    echo 'proot-distro login ubuntu' >> ~/.bashrc
    ```
- Now finally login to proot
    ```bash
    proot-distro login ubuntu
    apt update
    apt install sudo git
    ```

 - work-around for using pip on termux proot.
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
    # still does not return 3.9.x. In that case, execute another shell or just logout and login into termux again.
    ```
 - get flow-pilot
      ```bash
      cd ~/
      git clone https://github.com/flowdriveai/flowpilot.git
      cd flowpilot
      git submodule update --init
      ```
 - get dependencies
    ```bash
    cd flowpilot
    ./get_dependencies.sh
    ```

 - Build
    ```bash
    pip install -e . -v
    scons
    ```

## Part 2 (Installing flowpilot apk on phone)
- Download and install flowpilot apk from [releases](https://drive.google.com/file/d/1xb98naQ-cgAhaDRBjWH6CbzPVAGnSCvy/view?usp=share_link).
- Open it once and grant necessary permission. 
- Now, if using android 10+, long press the flowpilot app icon, click on `App info`, In App permissions section, click `storage/Files and media` and check `Allow management of all files`. Do the same for termux apk. 

## Part 3 (Setting up panda)
 **If your device is rooted:** 
 - Technically, it's possible to flash panda directly from phone if root access is available.
 - We are working on this, a guide should be up soon.

**If your phone is NOT rooted:**
 - You would need to flash panda from your PC running linux from the panda folder provided in flowpilot. 
 - `git clone https://github.com/flowdriveai/flowpilot.git && cd flowpilot && git submodule update --init`
 - `cd panda && ./board/get_sdk.sh`
 - `pip install -r requirements.txt`
 - `scons`
 - Setup `udev rules`. follow [this](https://github.com/commaai/panda#python) guide.
 - `./board/flash.sh`

# Installing on Desktop
These steps are tested on ubuntu. 

- Install java and android tools 
	```bash
	# setup jdk and anndroid sdk. requires java 11
	sudo apt update
	sudo apt install openjdk-11-jdk
	wget https://dl.google.com/android/repository/commandlinetools-linux-8092744_latest.zip
	unzip commandlinetools-linux-8092744_latest.zip
	mkdir -p ~/Android/Sdk/cmdline-tools/latest
	mv cmdline-tools/* ~/Android/Sdk/cmdline-tools/latest/
	rm -rf cmdline-tools
    echo 'export ANDROID_SDK_ROOT=$HOME/Android/Sdk' >> ~/.bashrc
    echo 'export PATH=$PATH:$HOME/Android/Sdk/cmdline-tools/latest/bin' >> ~/.bashrc
    source ~/.bashrc
	sdkmanager --install "platform-tools"
	sdkmanager --install "build-tools;32.0.0"
	```
- Install some basic dependencies
	```bash
	sudo apt install git
	```

 - get flow-pilot
    ```bash
    cd ~/
    git clone https://github.com/flowdriveai/flowpilot.git
    cd flowpilot
    git submodule update --init
    ```
- Install python3.9
    ```bash
    sudo apt install software-properties-common

    sudo add-apt-repository ppa:deadsnakes/ppa
    sudo apt install python3.9 python3.9-dev python3.9-distutils 
    ```
- Create virtual env and source it
    ```bash
    pip install pipenv
    pipenv shell
    ```
- get dependencies
   `./get_dependencies.sh`
    
 - Build
    ```bash
    pip install -e . -v
    scons
    ```
 - For using gpu accelaration, install opencl drivers for your gpu and set `USE_GPU` flag to "1" in `launch_flowpilot.sh`

# Launching flowpilot
Once everything is installed, run following command to launch flowpilot. Note: On android, termux window needs to be in foreground before running this script to launch the app. If app dosen't launches automatically, you may open it manually only after running the launch script.  
```bash
./launch_flowpilot.sh
```

# Up Next
See [FAQs](https://github.com/flowdriveai/flowpilot/wiki/FAQs)
