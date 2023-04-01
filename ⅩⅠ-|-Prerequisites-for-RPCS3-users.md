# This wiki page will detail users on every prerequisite/requirement before accessing Home online for the RPCS3 client.

ℹ️ | In order to play PlayStation®Home on RPCS3, you will need to utilize our **custom client**as we have made critical changes that are not in the core RPCS3 build. Our [custom client](https://github.com/DestinationHome/Destination-Home-Online/releases) has implemented new functions in order for online to work as intended for the end-user. Futhermore our latest iteration of our client for Closed Beta 2 has PlayStation Home already preloaded along with general fixes e.g., `MLAA Patch` `Enabled Keyboard functionality` `DNS Pre-enabled` [**libvdec.sprx**](https://github.com/RPCS3/rpcs3/issues/11751).
:---: | :---

ℹ️ | Windows users can skip all prerequisites if they use the preconfigured [package](https://github.com/DestinationHome/Destination-Home-Online/releases/download/V1.00/DH_CB2_RPCS3.zip) `DH_CB2_RPCS3.zip`.
:---: | :---


![Screenshot_1](https://user-images.githubusercontent.com/67494727/168122397-b0ecaeb9-1651-4743-bfac-349ec54e85e3.png)

# RPCS3 QuickStart Page:

ℹ️ | As referenced from the official RPCS3 QuickStart [page](https://rpcs3.net/quickstart) in regards to **recommended desktop PC requirements** RPCS3 developers have mentioned the following disclaimer "_The hardware requirements for running the emulator vary depending on your current configuration. We have listed the minimum and recommended hardware requirements below. For the best experience, users should be running within the recommended requirements. We cannot guarantee the performance of system specifications below the recommended requirements but you're always welcome to experiment._![Screenshot_3](https://user-images.githubusercontent.com/67494727/166646462-f395f08c-889e-4b69-83e7-0a24809cdeb8.png)![Screenshot_4](https://user-images.githubusercontent.com/67494727/166646466-2c626d96-5822-48c7-8f3e-8c828ee75407.png)
:---: | :---


ℹ️ | RPCS3 users will need to be whitelisted before accessing our servers. To get whitelisted please join our official discord [here](https://discord.com/invite/QguSBT3) for more information.
:---: | :---

ℹ️ | Users will need to create an [RPCN](https://wiki.rpcs3.net/index.php?title=Help:Netplay) account to access our Home servers as well. 
:---: | :---

# How to install firmware on RPCS3:

ℹ️ | This section will detail how to install the latest firmware on RPCS3. As of creating this page on `5/13/2022` the latest PlayStation 3 System Software is version [4.90](http://dus01.ps3.update.playstation.net/update/ps3/image/us/2022_0510_95307e1b51d3bcc33a274db91488d29f/PS3UPDAT.PUP). 
:---: | :---

```
MD5 Hash for Version 4.90: `05fe32f5dc8c78acbcd84d36ee7fdc5b`
```

**1.** Assuming you've downloaded the latest PlayStation 3 System Software version which is `4.90` as of `4/1/2023`. Navigate to the file directory where you have downloaded the `PS3UPDATE.PUP` as you will need to remember this location for **Step 2**.

**2.** Ensure that you have the custom RPCS3 client booted up on your PC. Next, you want to go to `File > Install Firmware` which will ask you to navigate to the directory where you have downloaded the `PS3UPDAT.PUP` file. Once you have selected the `PS3UPDAT.PUP` file from your given directory in the Windows Explorer File System menu click `Open` to install the PS3 firmware on your RPCS3 environment. Down below here are pictures representing the following steps:

![Screenshot_21](https://user-images.githubusercontent.com/67494727/168890015-412fc378-631e-40ce-aa8b-4b7cf7c95f9a.png)

![Step 2 and 3 Firmware RPCS3](https://user-images.githubusercontent.com/67494727/168893359-4ab882ab-5510-481d-9938-1d9c5d071243.png)

**3.** Once you have selected/open the `PS3UPDAT.PUP` file on **RPCS3** you should see the `RPCS3 Firmware Installer dialog box` that will ask you to install the latest firmware to your client. Simply click `Yes` to continue with this process. Once done, you will need to wait for the installation process to complete which can take a couple of moments. After this, you are now ready to start creating your RPCN account for PlayStation®Home!

![Step 4-Click-Yes-RPCS3-Firmware-Installer](https://user-images.githubusercontent.com/67494727/168894326-0c12d5e5-f2f0-4127-8c67-5a3119c5b88c.png)

# How to create your own RPCN Account:

ℹ️ | RPCN is an open-source server that emulates P2P match-matching done on the PS3. RPCN can also be used to communicate with private servers for games that require a dedicated server for multi-player features. In this regard, games that require a custom server will not work unless a fan-made private server is created. This information was sourced from the official RPCS3/RPCN [wiki](https://wiki.rpcs3.net/index.php?title=Help:Netplay#Supported_titles).
:---: | :---

**1.** Ensure that you are utilizing our latest RPCS3 [custom client](https://github.com/DestinationHome/Destination-Home-Online/releases) for PlayStation®Home. 

**2.** Next, you will need to navigate to the following setting `Configuration > RPCN > Account`. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/229267785-7d131815-4d34-4cf3-b3fc-c62a828008ea.png">
</p>

**3.** Now for the next process, you will see the `RPCN: Account` dialog box. The first step is to ensure that the `Server` option has been set to `Official RPCN Server`. Next, you will need to move forward and click the `Create Account` option. After that, you will need to create your unique user `Username`. In this example, I have used this **ID** `Nagato-DH-Beta-2` for this tutorial, which will be showcased in the graphic below.

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/229270893-7c2bfdc4-39cc-404f-acb7-ad0bd6a9d00d.png">
</p>

**4.** Once you have created your `NPID` username, you will need to set a unique password for your account. Be sure to **remember your custom password** because as I am writing this guide there is no method for resetting your password. **I recommend documenting your username & password in a safe place**.

- In the `RPCN: Password` dialog box you will see an entry field labeled `Enter your password:`. Once you have entered your unique password, you will need to scroll down to the second entry field labeled `Enter your password a second time:` to re-enter the password for confirmation.

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/229272056-e52794cc-4158-4f7a-a19d-4a43b472142c.png">
</p>

**5.** After you created your **custom password** for your account, click `Ok` and then you will be prompted to enter your **email address** within the `RPCN: Email` dialog box. Once you have typed in your email address in the first & second entry fields, you can press `Ok`. After submitting your email address, you will need to confirm in the `RPCN: Account Creation` dialog box that your email is correct. Next, you should check your email as you should receive your **RPCN token**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/229273240-120da9e6-11f5-4047-aa12-a89752c37ceb.png">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/229274148-dacf0472-9d95-4852-abfe-c385355eaf0f.png">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168225780-2ed1b441-36c6-4fd2-b912-75e6ed091206.png">
</p>


⚠️| Please be sure to not give out your unique RPCN token as this information is private. From the last image where you see my email, RPCN token request is a **fake** token, along with a fictitious `NPID`. This sample is for tutorial/documentation purposes.
:---: | :---

**6.** Lastly, you should copy & paste your `RPCN Token` in the `Token` field within the `RPCN: Username` Dialog Box and then click `Ok` to save your changes. In my example, I used my sample/fictitious token with the ID `1111111111111111` which is just for documentation needs. However, you should have a valid token that is needed to connect to RPCN servers & Home. The final step is

![RPCN Username Enter Token](https://user-images.githubusercontent.com/67494727/229275289-f840e98d-99f0-4eb3-ae28-0022ab835fff.png)

**7.** The final step is to verify that your account is connected to RPCN services! To do this simply, within the `RPCN: Account` dialog box you will need to select the `Test Account` option. It will take 5-10 seconds to verify if your account is fully authenticated. If you have followed all directions correctly you should see a message that states `Your account is valid`.

![Validd](https://user-images.githubusercontent.com/67494727/229275756-941f0781-fbd6-4a14-a52f-2b27d684d6b7.png)


# Recommend Configuration Settings for PlayStation Home on RPCS3:

 ℹ️ | In the next segment, we will focus on how to set all of the necessary/recommend settings to run Home in a stable environment. If you want to know RPCS3's recommended PC specifications to run RPCS3 please refer back to their [quick-start guide](https://rpcs3.net/quickstart).
:---: | :---

**1.** The first thing we need to do is open up the `Configuration` tab and navigate to the following option: `Configuration > CPU`

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168229006-028f38ae-4303-48e4-9934-d4881a057fbc.png">
</p>

**2.** After the `CPU` settings are open you will need to set your **CPU Configuration** as such:

- **PPU Decoder:** `Recompiler (LLVM)`
- **SPU Decoder:** `Recompiler (LLVM)`
- **SPU XFloat Accuracy:** `Approximate XFloat`
- **Additional Settings:** `Leave unchecked.`
- **TSX Instructions:** `Leave blank.`
- **SPU Block Size:** `Safe`
- **Preferred SPU Threads:** `Auto`

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168230238-d63574ff-7b6d-4a05-aa2e-f03cad369a29.png">
</p>

✅ | After setting your settings as showcased in the image above, be sure to click Apply to save your configuration.
:---: | :---


**2.** After the `GPU` settings are open you will need to set your **CPU Configuration** as such:

:loudspeaker: | Note the following GPU settings are just the minimum requirements. If your hardware is more than capable of running above the recommended RPCS3 quick-start settings, you are free to upscale PlayStation®Home, which I highly recommend. 
:---: | :---

- **Renderer:** `Vulkan` 
- **Graphics Device:** Select your dedicated GPU | In my case, I will be selecting my Graphic Device as `NVIDIA GeForce RTX 3050 Ti Laptop GPU`
- **Aspect Ratio:** `16:9`
- **Framelimit:** `Auto`
- **Anisotropic Filter:** `x16`
- **Framelimit:** `Auto`
- **Anti-Aliasing:** `Auto`
- **ZCULL Accuracy:** `Approximate (Fast)`
- **Default Resolution:** `1280x720 (Recommended)`
- **Resolution Scale (Disable Strict Mode):** `1080p`
- **Resolution Scale Threshold:** `24x24`
- **Upscaling:** `Enable FRS Upscaling`
- **RCAS Sharpening Strength:** `50% (Default)`
- **Shader Mode:** `Async (multi-threaded)`
- **Number of Shader Compiler Threads:** `Auto`
- **Additional Settings:** `Asynchronous Texture Streaming`

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168232838-f30ef629-9943-48f5-9c98-f1cf0e101453.png">
</p>

✅ | After setting your settings as showcased in the image above, be sure to click Apply to save your configuration.
:---: | :---

**3.** Next switch to the `Audio` tab, and set your settings as follows:

- **Audio Out**: `Cubeb`
- **Audio Channels:** `Downmix to Stereo`
- **Audio Settings:** Leave the following option unchecked `Convert to 16-bit`  
- **Music Handler:** `Qt`
- **Microphone Type:** `Disabled`
- **Audi Provider:** `CellAudio`
- **Master:** `100%`
- **Buffering:** `Enable Buffering`| Make sure this option is checked.
- **Audio Buffer Duration:** `100 ms`
- **Enable Time Stretching:** Leave the following option unchecked `Enable Time Stretching` 

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168238300-a17eec7d-eff1-493a-bcfb-df03f7ff99f4.png">
</p>

**4.** Next switch to the `I/O` tab, and set your settings as follows:

✅ | After setting your settings as showcased in the image above, be sure to click Apply to save your configuration.
:---: | :---

- **Keyboard Handler**: `Basic`
- **Mouse Handler**: `Basic`
- **Move Handler**: `Null`
- **Pad Handler Mode**: `Single-threaded`
- **Camera Input**: `Unknown`
- **Camera Handler**: `Null`
- **Camera**: `Default`
- **Camera Flip**: `No`
- **Buzz! emulated controller**: `Null` (use real Buzzers)
- **DJ Hero emulated turntable**: `Null`
- **Guitar Hero Live emulated guitar**: `Null`

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168244376-fb447603-592e-4ee4-8324-79175c86d12e.png">
</p>

**5.** Next switch to the `System` tab, and set your settings as follows:

:loudspeaker: | Note for this setting window, this should be depending on your own preferences. For instance, if you speak another language please choose your native language. 
:---: | :---

- **Keyboard Handler**: `English (US)`
- **Keyboard Handler**: `America`
- **Keyboard Handler**: `Enter with cross`
- **Disc cache**: Leave the following option unchecked `Clear cache automatically`  
- **Keyboard Handler**: `English keyboard (US standard)`
- **Console Time**: `Set to Now` | This will choose the current time & date, which is important since some minigames use the internal timeclock from the PS3.
- **Homebrew**: Leave the following option unchecked `Enable /host_root/`  

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168250036-1f6c88fe-906e-42a1-92f8-0cd4141dddb5.png">
</p>

**6.** Next switch to the `Network` tab, and set your settings as follows:

⚠️| The following Network Configuration settings are imperative to set correctly as this is the main method to access the Destination Home Online servers. Additionally, you will need to contact one of the developers to whitelist your RPCN ID before accessing our servers, to get whitelisted please join our Discord [here](https://discord.com/invite/QguSBT3).
:---: | :---

- **Network Status**: Connected
- **DNS**: `52.86.120.101`
- **PSN Status:** `RPCN`
- **IP/Hosts switches:** Must be blank.

<p align="center">
  <img src="https://user-images.githubusercontent.com/67494727/168255607-31abfcf8-4cb2-4a2e-bbac-da629e186201.png">
</p>

**7.** Next switch to the `Advanced` tab, and set your settings as follows:

- **Firmware Libraries**: Enable | `libvdec.sprx` (This fixes videos that use to display distorted visuals).

![libvdec sprx-video-fixed](https://user-images.githubusercontent.com/67494727/168256990-cd772633-de53-425b-8398-4cd804a135eb.png)


# PlayStation Home 1.87 Patch for MLAA:

:arrows_clockwise: | This section will detail how to patch the retail online client to fix broken textures on RPCS3. You can download the patch [here](https://github.com/DestinationHome/Destination-Home-Online/releases/download/V1.00/patch.yml). If you are interested to see the contents/code of this patch you can check it out our Gist [repo](https://gist.githubusercontent.com/I-Knight-I/70f1a297ae1c23d09f2d1356a6eb7d9d/raw/b679ce21b5d9d4ee374f57b63ff56df56e1c16c3/patch.yml). 
:---: | :---
  
**1.** After you have downloaded our official `patch.yml` file that has been provided to you in this guide and our [releases](https://github.com/DestinationHome/Destination-Home-Online/releases/tag/V1.00) page. Ensure that your RPCS3 client is **active**.

**2.** In the `root` of your RPCS3 folder, you want to create a folder called `patches` if it's not already in your directory.

![patches-root-folder](https://user-images.githubusercontent.com/67494727/168447484-5ddf084e-eac2-4168-9b10-d16d534d1fda.png)

**3.** In RPCS3, go to `Manage > Game Patches`. After waiting for a few moments, you should see the **Update Dialog? dialog box**. It will ask you **Do you want to update?** click `No` to not update patches. Next in the search bar type `PlayStation:Home` and then find `PlayStation: Home > NPIA00005 v.01.87 > Tick the checkbox for Disable MLAA > Apply > Save`. If you are stuck on this step please refer to the [video](https://youtu.be/_zBbcoffPCQ) as a supplemental resource. Alternatively, you can click on the thumbnail below which will take you to the guide as well. 

[![Watch the video](https://user-images.githubusercontent.com/67494727/168450433-5fe546f1-da6e-4889-af6c-6917b1d3b335.png)](https://youtu.be/_zBbcoffPCQ)


