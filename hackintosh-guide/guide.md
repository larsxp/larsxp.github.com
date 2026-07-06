# 🍏 Hackintosh Guide
This Guide Provides everything to create your own hackintosh (a Computer running MacOS without being from Apple)

## ⚠️ Disclaimer
**Everything in this Guide is provided as it is. NO WARRANTY OR ACCURATENESS IS GIVEN FOR ANY STEP. <u>Proceed at your own risk!</u>**

## © Copyright
This Guide and all its contents are ©2026 larsxp. All Rights Reserved. The Contents are taken by a personal analysis of [The easy way to install macOS](https://youtu.be/S7neu7Dprl0). All contents with a ² mark are from sources of personal research.

## 🖥️ Guide
You have a brand new Computer but with nothing on it, no Operating System and no files. 
1. Install Windows
	- [Download Windows 10 or newer](https://www.microsoft.com/de-de/software-download/windows10)
	- Install Windows on your PC
2. EFI
	- [Download OpenCore Simplify](https://github.com/lzhoang2801/OpCore-Simplify/archive/refs/heads/main.zip)
	- Extract the ``OpCore-Simplify-main.zip`` file anywhere you want
	- Run the ``OpCore-Simplify.bat`` file
		- If you're getting prompted ``Do you want to skip the update process (Y/n)`` or something similar: Type ``Y`` and press ``Enter``
		- If you're getting the Error ``Python was not found on the system or in the PATH var.``, type ``y`` and press ``Enter``
	- Enter ``1`` to select ``Select Hardware Report`` and press ``Enter``
	- Enter ``E`` to select ``Export hardware report (Recommended)`` and press ``Enter``
	- Example Output: 
		```
		1. CPU:
			- AMD Ryzen 5 7500F 6-Core Processor: Up to macOS Tahoe 26
		2. GPU:
			- ...
		```
		- That means: Your CPU supports Up to macOS Tahoe 26
		- If you get different ``Up to ...`` Values, the lowest Value is the newest Version that's safe to install
		- If you get an Error like ``You cannot install macOS without a supported GPU.``, change your GPU and try again²
	- Select your macOS Version you want to install
	- **Also read the notes above** ``Q. Quit``
	- Enter a number
	- You now should get taken back to the main menu
	- Enter ``6`` to select ``Build OpenCore EFI`` and press ``Enter``
	- It'll download the necessary files
	- When you're at the ``Choosing Codec Layout ID`` Menu, just enter the number of the green highlighted Value and press ``Enter``
	- It should open an Explorer Window, showing your ``EFI`` folder
	- The ``EFI`` Folder should have 2 Subfolders: ``BOOT`` & ``OC``
3. USB Installer
	1. UTBMap Kext
		- [Download the USBToolBox tool](https://github.com/USBToolBox/tool/releases/download/0.2/Windows.exe)
		- Open the Downloaded ``Windows.exe``
		- Type ``D`` to select ``Discover Ports`` and press ``Enter``
		- When the process shows the Computers Ports: Press ``B``, then ``Enter``
		- You should go back to the main menu
		- Type ``S`` to select ``Select Ports and Build Kext`` and press ``Enter``
		- Type ``K`` to select ``Build UTBMap.kext (requires USBToolBox.kext)`` and press ``Enter``
			- If you get something like ``The following controllers have no enabled ports``: Type ``D`` to ``Disable`` the Controller -> macOS is gonna think there's nothing plugged in²
		- It'll Create the ``UTBMap.kext`` folder and print the folders location (often saved as ``C:\Users\%username%\Downloads\UTBMap.kext``)
		- Copy or move the ``UTBMap.kext`` folder into the ``EFI/OC/Kexts`` folder
	2. USBToolBox Kext
		- [Download the USBToolBox kext](https://github.com/USBToolBox/kext/releases/download/1.2.0/USBToolBox-1.2.0-RELEASE.zip)
		- Extract the ``USBToolBox-1.2.0-RELEASE.zip`` file anywhere you want
		- Copy or move the ``USBToolBox.kext`` folder into the ``EFI/OC/Kexts`` folder
		- You now should have the ``UTBMap.kext`` and the ``USBToolBox.kext`` folders alongside the other folders inside of the ``EFI/OC/Kexts`` folder
	3. OCAuxiliaryTools
		- [Download the Windows Version of OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools/releases/download/20250001/OCAT-Win64.zip) 
		- Extract the ``OCAT-Win64.zip/OCAT-Win64`` folder anywhere you want
		- Run the ``OCAuxiliaryTools.exe`` file
		- Press ``Ctrl+O`` and select the ``EFI/OC/config.plist`` file
		- At the left side-panel, select ``Kernel``
		- Click the ``+`` at the far right column
		- Select the ``EFI/OC/Kexts/USBToolBox.kext`` and the ``EFI/OC/Kexts/UTBMap.kext`` folders
		- Make sure ``Enabled`` is set to ``true`` for both folders
		- Click the ``Safe`` Icon in the row below ``File Edit Help`` and left to the ``Search`` field
			- If your experiencing a black-screen at the boot, set the boot parameters like told in [5:26](https://youtu.be/S7neu7Dprl0?t=326) (This Part is too hard to explain in plain text)
			- Don't forget to click the ``Safe`` icon again
	4. OpenCorePkg
		- [Download OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases/download/1.0.7/OpenCore-1.0.7-RELEASE.zip)
		- Extract the ``OpenCore-1.0.7-RELEASE.zip`` file anywhere you want
		- Navigate to ``OpenCore-1.0.7-RELEASE/Utilities/macrecovery``
		- Right Click -> ``Open in Terminal``
		- Open the [Legacy macOS: Online Method](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/mac-install-recovery.html) page
		- Scroll a little bit down untill you see ``Instructions for running are quite simple, choose ...``
		- Copy the listed command for the macOS Version you want to install
		- Run it in the Command Window you just opened
			- You may need to change the ``python3 ./macrecovery.py ...`` to ``python ./macrecovery.py ...``
		- It'll start downloading the macOS recovery image which is used to install macOS
		- When the download completed, open the ``macrecovery`` folder again
		- You'll see a new folder appeared, called ``com.apple.recovery.boot``
	5. Make it all ready
		- [Download Rufus](https://github.com/pbatard/rufus/releases/download/v4.15/rufus-4.15.exe)
		- Plug a ``USB Flash Drive`` into your computer
		- It should be at least 8GB
		- Open ``rufus-4.15.exe``
		- Select the Flash Drive
		- Set ``Boot selection`` to ``Non bootable``
		- Set ``Partition scheme`` to ``GPT``
		- Set ``Target System`` to ``BIOS or UEFI`` if not set already
		- You can modify the ``Volume Label`` but it's not essential
		- Set the ``File System`` to ``FAT32`` or ``Large FAT32`` 
		- Click ``Start``
			- **IMPORTANT:**
			- **ALL DATA WILL BE LOST ON THAT USB DRIVE**
			- **CONTINUE AT YOUR OWN RISK**
			- Rufus will ask for confirmation
		- Once that's done, open your Flash Drive in Explorer and delete the two ``autorun`` files
		- Copy the ``EFI`` file and the ``com.apple.recovery.boot`` folders on the Flash Drive
4. Install macOS
	- Boot from your Flash Drive
		- If it doesn't work, try disabling ``Secure Boot`` in your BIOS/UEFI **at your own risk**
	- In the Boot Menu that appears, select the name of your Flash Drive
	- It will start in the ``macOS recovery`` Mode
	- Open ``Disk Utility``
	- Click on ``View`` and Select ``Show All Devices``
	- Select your Hard Drive 
	- Click ``Erase``
		- **ALL DATA WILL BE LOST ON THAT Hard DRIVE**
		- **CONTINUE AT YOUR OWN RISK**
		- Set ``Name`` to whatever you want (here: ``macOS Drive``)
		- Set ``Format`` to ``APFS`` if not set already
		- Set ``Scheme`` to ``GUID Partition Map`` if not set already
		- Click ``Erase``
	- Once that's done, close ``Disk Utility`` by clicking the red circle which shows a <u>X</u> symbol on hover
	- Back at the main menu, select the second option: ``Reinstall macOS ...`` and click ``Continue``
	- Click ``Continue`` again
	- Select the Hard Drive you just formatted (here: ``macOS Drive``) and click ``Continue``
	- It'll start installing macOS on that Hard Drive now, this may take some time
	- When the installation is done, **DO NOT UNPLUG YOUR USB DRIVE YET** but complete the macOS Onboarding
	- You now should be at the macOS Desktop
5. Saving Bootloader to macOS
	1. Mount the systems target location
		- **The following steps are very important,**
		- **otherwise macOS WILL NOT BOOT in the future**
		- [Download the macOS Version of OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools/releases/download/20250001/OCAT_Mac.dmg)
		- Open the ``OCAT_Mac.dmg`` file and the ``OCAuxiliaryTools`` Application inside it
		- You should get an error called:
			```
			"OCAuxiliaryTools" Not Opened
			Apple could not verify "OCAuxiliaryTools" is free malware that may harm your Mac or compromise your privacy.
			```
		- Click ``Done``
		- Open ``System Settings``
		- Navigate to ``Privacy & Security``
		- Scroll down to ``"OCAuxiliaryTools" was blocked to protect your Mac.``
		- Click ``Open Anyway`` and confirm the security popup with ``Open Anyway``
		- Verify your macOS user password and click ``OK``
			- This prompt is issued by the macOS Privacy & Security Service, **not by OCAuxiliaryTools**
		- ``OCAuxiliaryTools`` should open now
		- In the far top menu row alongside the Apple Logo, select ``Edit`` -> ``Mount ESP``
		- Select your macOS Hard Drive (``macOS Drive``)
		- Click ``Mount``
		- Enter your macOS user password to confirm
	2. Copy the Bootloader
		- Open ``Finder``
		- In the Left menus column ``Locations``, select ``EFI`` and copy **YOUR** ``EFI`` folder from your Flash Drive to the **MOUNTED** ``EFI`` location
## 🎉 Congrats
You successfully installed macOS on a non-Apple Device.

## 📦 Credits
All tools used in this guide belong to their respective owners.


_Last Updated: June 5, 2026_

