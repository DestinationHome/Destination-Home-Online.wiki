# This wiki page will document how users can install/play PlayStation®Home on PS3 once again.

![PlayStationÂ®Home_3](https://user-images.githubusercontent.com/67494727/166851771-64ed4e39-70a7-4569-a2f0-45e48c9b7113.png)


ℹ️ | Note that the following guide will **require** you to be on either **HEN/HFW (Hybrid Firmware)** or **Custom firmware** to install our custom PlayStation®Home package file for PS3. The Destination Home Team extremely recommends for users convert back to OFW *Official Firmware*. 
:---: | :--- 

<h1 align="center">📁 File Sharing 📁</h1> 

- In addition to this, users who **already** have PlayStation Home on their device should highly consider donating their data to the team as you will still need to download our custom package. By donating your PlayStation®Home data we can implement original Home content back into our online services. For more information on how you can help out the Destination Home Project check out the official guide PlayStation®Home Cache Extraction Guide [here](https://nagato.gitbook.io/playstation-home-cache-extraction-guide1/table-of-contents/updating-your-ps3-to-hybrid-firmware).

⚠️ | Lastly, I also strongly suggest for users to watch my [official latest HEN how-to video guide](https://youtu.be/gb1vdnsn70k) as it covers all of the necessary steps to convert your official firmware system to HFW/HEN. ![PS3-HEN-4 89](https://user-images.githubusercontent.com/67494727/169696162-e4f4a442-1285-4b13-8cf9-8eb3971aec5c.png)
:---: | :---

<h1 align="center">Without further ado, let's get back 🏠</h1>

**1.** Download the latest [**PlayStation®Home 1.86 OFW patched PKG file**](https://github.com/DestinationHome/Destination-Home-Online/releases/download/V1.00/PlayStation-Home-Online-Beta-2-Phase-.1-12-2023.pkg) and download it to any file directory on your computer.

**2.** Download and install the [**latest version of Hybrid Firmware**](https://mega.nz/file/PVRWULBQ#YMRfhIn6owEzXYTHZR4l_hiiRKr7BvtJWfWbO-IcEDw) "HFW" which is 4.90.1 `As of 3/30/2023`.

  ```
   MD5 Hash for 4.90.1 HFW: 5eaef6cf25b6c319228de713b270e464
   ```

⚠️ | IMPORTANT INFORMATION: PLEASE CHECK YOUR MD5 Hash before updating your console to avoid any bricks. By checking your MD5 hash, you can verify that you're downloading the correct update and your firmware is not corrupt. You can use the [emn178.github.io](https://emn178.github.io/online-tools/md5_checksum.html) hash checker for this process. Please refer back to the [latest HEN tutorial](https://youtu.be/oJWhmBwlCcQ) if you need a reminder on how to check your MD5 hash.
:---: | :---
 
**3.** The third step is to format your USB to `FAT32` with either Windows File Explorer or [Rufus](https://rufus.ie/en/). If your USB is already on `FAT32` you can skip this step. You can use this video [here](https://www.youtube.com/watch?v=Wg1aVe-PxT0), if you need a visual representation of how to correctly format your USB to FAT32 or you can use my [HEN tutorial](https://youtu.be/oJWhmBwlCcQ).

**4.** The fourth step is to drag the PlayStation®Home 1.86 OFW Patched PKG [file](https://github.com/DestinationHome/Destination-Home-Online/releases/download/V1.00/PlayStation-Home-Online-Beta-2-Phase-.1-12-2023.pkg) `PlayStation-Home-Online-Beta-2-Phase-[1-12-2023].pkg` to the `root` of your USB device. Down below here is a graphic for your review:

![Screenshot_23](https://user-images.githubusercontent.com/67494727/229220170-10c4bf1f-3fe5-4262-bd91-ec06d28babf3.png)

**5.** Now that we are on file system `FAT32`, you will want to rename the HFW firmware to `PS3UPDAT.PUP`

ℹ️ | Make sure that the filename is in all capital letters: `PS3UPDAT.PUP` You want to ensure that you transfer the `PS3UPDAT.PUP` file to the following directory on your `FAT32` USB device: `PS3/UPDATE/PS3UPDAT.PUP`.
:---: | :---

![spaces_Bh88rHM89CgIoiWCzo4Y_uploads_PruORFUV81NKvQkCEtGV_PS3 UPDATE](https://user-images.githubusercontent.com/67494727/229221251-939df2e2-cb4d-4e92-b419-1e86ac7bdf4d.png)

ℹ️ | As well before installing the firmware on your PS3 please verify the MD5 hash via [emn178.github.io](https://emn178.github.io/) hash. This is the MD5 Hash: `5eaef6cf25b6c319228de713b270e464`
:---: | :---

⚠️ | NOT VERIFYING YOUR MD5 HASH CAN RESULT IN A BRICKED CONSOLE. 
:---: | :---

**6.** Step 6 deals with **Updating our console**. Now that your USB is now formatted to `FAT32` and has the update file you can now plug your USB into the rightmost USB port on your PS3 (The USB port that is nearest to your Blu-ray drive).

![YouTube Thumbnails (1)](https://user-images.githubusercontent.com/67494727/229221503-ba5917b6-c9cf-4fc0-9ab4-66acc710c52c.png)

ℹ️ | Make sure as well to disable your Wi-Fi connection and take any disc that might be in your PS3 Blu-ray drive. This ensures that you’re not downloading the latest live firmware from Sony's Servers for the PS3.
:---: | :---

ℹ️ | Now go into System Settings and Update via Storage Media. If you have done everything correctly, you should see the following screen:![Screenshot 2022-05-20 08-49-22](https://2708855370-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FBh88rHM89CgIoiWCzo4Y%2Fuploads%2FbCf3srKqtlaqqo8sGv5Q%2FScreenshot_2023-03-13_20-44-05.png?alt=media&token=571ceb97-b229-46c9-8322-598e038b3181)
:---: | :---

ℹ️ | If you see this screen just click OK and proceed with the on-screen instructions. Once your PS3 has successfully updated we can start on the next segment of this process which is activating **HEN Enabler**.
:---: | :---

<h2 align="center">⚙️ Activating HEN Enabler</h2>

<h4 align="center">Now that you have successfully installed HFW 4.90.1 onto your device. Now we need to install HEN.</h4>

ℹ️ | Installing HEN can take a while to install. The PS3 has to successfully receive a custom payload that will allow your PS3 to be hacked. This process can take multiple tries before HEN is initialized on your device. As well this process may require you to reset your PS3 MULTIPLE TIMES.
:---: | :---

**7.** First we need to configure our **Network Settings** in the PS3 **Internet Browser**. Under the `Network` column in *XMB*, please enter into the `Internet Browser` application. Once you're in the Internet Browser we're going to delete some files within the browser. Click `Triangle` on your PS3 controller which will display a side menu as showcased here:

![118722428-24ada980-b7fa-11eb-9a0a-ded123132166](https://user-images.githubusercontent.com/67494727/166163715-96343599-5919-4439-a8d0-ee5537a3b94e.png)

**8.** Assuming that the side menu is still activated on your PS3, go to the Tools tab. From the Tools tab we need to **disable/clear** the following features:

- `Confirm Browser Close` turn this setting `Off`
- `Home Page` make sure to set this setting as `Blank Page`
- Make sure to `Delete Cookies` and click `Yes` to confirm this setting.
- Make sure to `Delete Search History` and click `Yes` to confirm this setting.
- Make sure to `Delete Cache` and click `Yes` to confirm this setting.
- Make sure to `Delete Authentication Information` to confirm this setting.

**9.** Once all of the following settings have been initialized. Within the `Internet Browser` you want to go to [ps3addict.github.io](https://ps3addict.github.io/).

![118725001-58d69980-b7fd-11eb-9134-4bef78ea0d68](https://2708855370-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FBh88rHM89CgIoiWCzo4Y%2Fuploads%2FejXvLhC7VI57edh49oqo%2FScreenshot_26.png?alt=media&token=9008e456-b5e3-4a2c-933a-def22fd006b4)

Now that you are on `https://ps3addict.github.io/` you want to hover over & select the following option `Imn7 Auto HEN Installer (HEN 3.2.0 ON HFW 4.90)` tab. Once you have launched that option you should be redirected to the `PS3 HEN Installer page` which will download a file called `PS3HEN.p3t`

![Screenshot_2023-04-01_11-29-32](https://user-images.githubusercontent.com/67494727/229299219-1611f365-049d-4829-88a5-620b57625610.png)

![Screenshot_2023-04-01_11-36-07](https://user-images.githubusercontent.com/67494727/229299377-fd06ae15-1c57-421f-847f-6193f1650a37.png)

**10.** Once the `PS3HEN.p3t` file has been downloaded, within the `PS3 HEN Installer page` select the option that states `Initialize HEN installer` once the process has initialized you should see a green message stating that the HEN installer initialized successfully.

![STEP 5](https://user-images.githubusercontent.com/67494727/166164222-60302eac-0e88-4784-b768-28a7a6739142.png)

**11.** The next option that you want to select within the `PS3 HEN Installer page` is `Install HEN` only if you got the `HEN installer initialized successfully message`. Once HEN has been activated you should get an image that states `Welcome to HEN 3.2.0`.

![118724992-570cd600-b7fd-11eb-8e7b-c7ea8aa3bc0a](https://user-images.githubusercontent.com/67494727/166164317-e4899e47-05ba-43d9-8cdc-0b264b4cd4ec.png)

**12.** Once you see the `Welcome to HEN 3.2.0 message` you can exit out of the `Internet Browser`. Once you have exited the browser, you should see a package `.pkg file` being downloaded to your PS3. The file is 11MB and is called `Latest_HEN_Installer_signed.pkg` Let this package file be fully installed before restarting your PS3.

![Latest HEN installer signed pkg](https://user-images.githubusercontent.com/67494727/166173568-5a64d822-d1e0-4a6c-95fd-1d893f5e6095.png)

**13.** Once you start back up your PS3 head over to the `Game` column you should see 2 new options on your XMB which is `★ Enable HEN` & `★ Package Manager`. If you have these 2 new options that means HEN has been successfully installed.

![enable hennnnnnnnnnnnnnnnnn](https://user-images.githubusercontent.com/67494727/166165237-d04cc33e-ff4a-4ecc-a39e-8fb3343a860c.png)

**14.** Now that you have successfully installed HFW/HEN onto your device and you’ve just restarted your console, please connect your USB drive to the `right-most` USB slot (the one that is closest to your BluRay drive). Considering that you already have the [**PlayStation®Home 1.86 OFW patched PKG file**](https://github.com/DestinationHome/Destination-Home-Online/releases/download/V1.00/PlayStation-Home-Online-Beta-2-Phase-.1-12-2023.pkg) on the `root` of your USB, please go to the `★ Enable HEN` option to launch the payload to allow you to run Homebrew. Once you get the HEN notification enabled you can now exit the browser.

⚠️ | Once again be sure that you are not connected to PlayStation®Network while utilizing any sort of Homebrew or you are at risk of getting your console banned.
:---: | :---

- Once you `★ Enable HEN` you should see `★ Package Manager` click `X` to open up Package Manager and go to the 2nd option that states `★ Install Package Files > Standard > PlayStation-Home-Online-Beta-2-Phase-[1-12-2023].pkg` you should see the [**PlayStation®Home 1.86 OFW patched PKG file**](https://github.com/DestinationHome/Destination-Home-Online/releases/download/V1.00/PlayStation-Home-Online-Beta-2-Phase-.1-12-2023.pkg). To install the PKG just hit `X` to install the package, once you installed the package you should see PlayStation®Home under the PlayStation™Network icon. If you are stuck on this step, please check out the comprehensive infographic below:

![PlayStation-Home-How-To-Install](https://user-images.githubusercontent.com/67494727/168465478-979090a9-6080-490f-8841-5ab6f426bf56.png)
![PlayStation-Home-How-To-Install-5-6-step](https://user-images.githubusercontent.com/67494727/168465480-e66147fe-fc9b-42b8-a562-a40012428cee.png)

<h2 align="center">🧰 Switching to our Public DNS Settings</h2>

**15.** On your PS3 XMB under the `Settings` column navigate to the `Network Settings` option.

![UEEEEE](https://user-images.githubusercontent.com/67494727/166166992-bd0d24ec-4b54-429a-a0d9-ff8f5d4253ea.png)

**16.** Scroll down to the third option `Internet Connection Settings` to modify your original network configuration.

![Screenshot Network 3](https://user-images.githubusercontent.com/67494727/166166887-cb9d6124-159e-4e57-9363-d956d8984c71.png)

**17.** As for the next step you need to choose `Custom`, as the `Easy` option will not allow you to change your DNS to be a custom value. 

![Screenshot_11](https://user-images.githubusercontent.com/67494727/166166919-e52e22f1-eda7-4455-88a1-27dc4f805e13.png)

**18** Once you have connected to your `WLAN Settings` for your Home network, and you see the `IP Address Setting` pane, please select `Automatic`

**19.** When you are on the `DHCP Host Name setting` select the option `Do Not Set`.

**20.** In the `DNS Setting` window, select the `Manual` option.

![dns settings ps3](https://user-images.githubusercontent.com/67494727/166167771-d0a2ccc2-09f9-4c20-b206-f9d4ee78e3b3.png)

**21.** This step is `vital` for you to access our Home servers, you will need to enter the following information in the DNS options

- **Primary DNS:** `52.86.120.101`
- **Secondary DNS:** `8.8.8.8`

![Screenshot_2023-03-31_10-18-09](https://user-images.githubusercontent.com/67494727/229264895-67f76224-ae11-43f9-84c8-3aa1fb0ccaf0.png)


**22.** On the `MTU Setting` window, select the `Automatic` option.

![automatic MTU](https://user-images.githubusercontent.com/67494727/166167750-f5d05957-dadf-4f88-b3d5-d512d6e66a07.png)

**23.** On the `Do Not Use` window, select the `Do Not Use` option.

![DO NOT USE](https://user-images.githubusercontent.com/67494727/166167740-75afc960-dbbd-4f29-b2fe-6f2ec64497d5.png)

**24.** On the `UPnP` window, select the `Enable` option.

![UPNP](https://user-images.githubusercontent.com/67494727/166167728-b71861d0-a80d-4bf1-80f0-37dcb4c859a0.png)

**25.** Lastly, confirm your networking settings & then sign back into PlayStation™Network. Once you are on PlayStation™Network, you should be able to finally replay PlayStation®Home on PS3!

![confirm your settingssssss](https://user-images.githubusercontent.com/67494727/166167725-71c487d2-bfd5-43fc-b0f2-1dad317e46a2.png)

<h2 align="center">🔄 Reverting back to Official Firmware</h2>

**26.** As stated before Official Firmware is the safest way to play PlayStation®Home as running any kind of *Custom firmware* you are at risk to get banned on PlayStation™Network. The Destination Home is not responsible for any accounts that may get banned for you using your account on custom firmware, as we have made it clear on the best option for our community to play Home. To revert back to OFW simply, just [download](https://www.playstation.com/en-us/support/hardware/ps3/system-software/) the latest PS3 System Software version and place the **PS3UPDAT.PUP** file, in the following directory: 

```
PS3/UPDATE/PS3UPDAT.PUP
```

Then go to `System Update` > `Update via Storage Media`. Next, follow the on-screen prompt to complete the update. Once your system has successfully updated, you will still be able to PlayStation®Home normal.

![Screenshot_2023-04-01_00-55-45](https://user-images.githubusercontent.com/67494727/229275968-cd272a7a-c6d2-44b6-84c9-a43ac7fc9cd0.png)



