# Preparation

For this whole guide, you will need the following requirements:
* A Windows PC (Windows 7 or higher).
* A supported Lumia phone.
* 8 GB of free storage on the PC.
* 6 GB of free storage on the Lumia.
* Windows Phone 8.1 or Windows 10 Mobile (1607 or older) installed in your Lumia.

You need the following programs/resources:
* [WPinternals](https://github.com/ReneLergner/WPinternals)
* [Windows 10 ARM](https://bit.ly/33ap8dq)
* [WFAv7 Driver Downloader](https://github.com/RedGreenBlue09/WFAv7_Installer/archive/refs/heads/master.zip)

# Unlocking the bootloader

### Getting started

Now, extract and open WPinternals. Remember to extract all files in the zip to the same folder. The program will not work properly if a file is missing.  
Carefully read through the `Getting Started` page.

### Download firmware

On the Lumia, boot into Windows Phone. Connect the device to your computer, your phone information should appear in the `Info` page.  
Go to `Download` page. In the `Model` section, click `Search`, then `Download all`.

<img src="https://github.com/RedGreenBlue09/WFAv7_Installer/assets/59783856/46ff57fe-cce3-4934-8ffa-91200c217a06" alt="Download page" width="800"/>

In case you are unable to download, or the download is too slow: [LumiaFirmware](https://lumiafirmware.com)

### Do the unlocking

Go to `Unlock bootloader` page.

<details>
  <summary>Donor FFU</summary>

  Visit [LumiaFirmware](https://lumiafirmware.com), find an FFU that has a supported version showed in `Getting started` (it could be other phone FFUs).  
  Pick Lumia 950 or XL with version `10.0.10586.318` for good results.

</details>

<img src="https://github.com/RedGreenBlue09/WFAv7_Installer/assets/59783856/c4f4bbf6-dda4-4376-9387-279424fb3cfc" alt="Unlock bootloader page" width="800"/>

Click `Unlock`. The unlocking process will reboot your phone many many times, do not disconnect the phone. Wait until it shows "finished".

# Reboot to Mass Storage mode
Wait for your phone to boot back to Windows Phone. After that, go to `Manual mode`, then select `Switch to Mass-Storage-mode`.

<img src="https://github.com/RedGreenBlue09/WFAv7_Installer/assets/59783856/ef20c08c-ef59-4ad3-81ab-c7dbfd69bae1" alt="Manual mode page" width="800"/>

Your phone's screen should appear black right now. `MainOS` drive should appears in File Explorer. At this point, you are ready to move on to the next part.

# The next part: [Create a partition for Windows 10 ARM](https://github.com/RedGreenBlue09/WFAv7_Installer/wiki/Create-a-partition-for-Windows-10-ARM)