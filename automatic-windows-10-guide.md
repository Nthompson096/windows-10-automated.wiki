# TL;DR
This wiki provides instructions and commands for various tasks related to Windows installations and operations. Here is a summary of the key points:

## Open the WIM inside the ADK

open up a WIM inside the ADK (listed below) that's not inside the ISO (store it inside the desktop), if you have already, download the answer file or create your own; select the windows edition, and associate the WIM with the answer file. It will ask you to create a catalog, click yes.

**Converting BIOS to UEFI**

To convert a BIOS installation to UEFI, follow the instructions provided in the mentioned link: [Convert Legacy BIOS to UEFI.](https://web.archive.org/web/20221015050220/https://www.maketecheasier.com/convert-legacy-bios-uefi-windows10/)
The process involves using the mbr2gpt command in the command prompt while in windows diagnostics mode.

**Automated Windows 11/10 Installation**

To automate Windows 11/10 installation, you need to:
Install the Windows Assessment and Deployment Kit (ADK) with the Windows Deployment Tools.
Obtain or create a Windows ISO file.

**Generate an answer file using tools like the Windows Answer File Generator.**

Use the generated answer file to configure various settings during the installation process.
Save the answer file as autounattend.xml and include it in the ISO or on a USB drive.

**Additional Commands**

Various commands are provided for different tasks, including:

Mounting and extracting an ISO file in Linux: 

     mount -o loop <image>.iso /mnt/iso

<br>

     sudo cp -r /mnt/iso/* /path/to/dir

Creating an ISO file in Linux (MBR): 

	mkisofs -o /path/to/new_windows.iso -b boot/etfsboot.com -no-emul-boot -boot-load-size 8 -iso-level 3 -udf /path/to/windows_files


UEFI:

```
mkisofs -o /path/to/new_windows.iso -b boot/etfsboot.com -no-emul-boot -boot-load-size 8 -iso-level 3 -udf -eltorito-alt-boot -eltorito-platform 0xEF -eltorito-boot efi/microsoft/boot/efisys_noprompt.bin -no-emul-boot /path/to/windows_files
```

With the UEFI install, you don't have to convert the OS to MBR/BIOS, and everything should install fine. however if you're having issues somehow I'll keep the rest here.

Checking regional settings: 

	dism /online /get-intl

Validating and converting a Windows image: 

	dism /Get-WimInfo /Wimfile:<path_to_wim_file> and dism /Export-Image /SourceImageFile:<source_file> /DestinationImageFile:<destination_file> /Compress:Max /CheckIntegrity

For more detailed instructions please read the rest of the article.

# windows 11/10 setup and the likes

However there is a work around to convert BIOS into uefi

enter your windows environment; hold down ```shift``` and got to start and reset your machine,  If shift doesn't work force reboot two times; select troubleshoot and enter commandline
it will ask you for a password if you had set one, enter it or hit enter if not.

### Already have a ISO (linux)

    mount -o loop <image>.iso /mnt/iso


### Extract the ISO contents:

     sudo cp -r /mnt/iso/* /path/to/dir

You can share this to a drive, or a smb-drive.

### Creating a ISO (linux)

MBR (per chatGPT):

    mkisofs -o /path/to/new_windows.iso -b boot/etfsboot.com -no-emul-boot -boot-load-size 8 -iso-level 3 -udf /path/to/windows_files


UEFI:
```
mkisofs -o /path/to/new_windows.iso -b boot/etfsboot.com -no-emul-boot -boot-load-size 8 -iso-level 3 -udf -eltorito-alt-boot -eltorito-platform 0xEF -eltorito-boot efi/microsoft/boot/efisys_noprompt.bin -no-emul-boot /path/to/windows_files
```

With the UEFI install, you don't have to convert the OS to MBR/BIOS, and everything should install fine. however if you're having issues somehow I'll keep the rest here.

Remember if this fails you may just have to create the ISO with ADK and use the extracted files with linux. You would still need the wim files and such so it's best to get the ADK.

## converting BIOS to UEFI
These are the commands you need to enter in the command prompt when in troubleshooting mode (command line)

    mbr2gpt /validate

<br>

    mbr2gpt /validate /allowFullOS

<br>

    mbr2gpt /convert

[More info on what to do if you have any errors](https://web.archive.org/web/20221015050220/https://www.maketecheasier.com/convert-legacy-bios-uefi-windows10/)

## Installing ADK

before we can do that install the ADK and only have windows deployment tools checked during the install then proceed with the ADK install also be sure that you've downloaded the windows 10/11 iso, either extract the ISO with the usb creation tool kit (will require some ESD wrangling) or just get the ISO

## Opening up a WIM inside a ADK.

open up a WIM inside the ADK that's not inside the ISO (store it inside the desktop), if you have already, download the answer file or create your own; select the windows edition, and associate the WIM with the answer file. It will ask you to create a catalog, click yes.

## Generating an answer file:

[Use this site to generate these files](https://www.windowsafg.com/); you can edit the file with notepad or ADK (What I'd prefer) and edit or add things out/in.

You may also use the answer file here that I've already [generated, this is MBR](https://raw.githubusercontent.com/Nthompson096/windows-10-automated/main/autounattend.xml), you can edit this with a text editor or the answer file generator provided by Microsoft. 

### To extract a WIM file (chatGPT)

TL;DR: To extract a Windows Imaging Format (WIM) file, you can use the built-in DISM tool, third-party extraction software like 7-Zip, or PowerShell commands.

Here are a few methods to extract a WIM file:

Using DISM (Deployment Image Servicing and Management):

Open Command Prompt or PowerShell as an administrator.
Use the following command:

	dism /mount-wim /wimfile:<path_to_wim_file> /index:<image_index> /mountdir:<target_directory>

Replace `<path_to_wim_file>` with the location of the WIM file, `<image_index>` with the index number of the image you want to extract (usually 1 for the first image), and `<target_directory>` with the location where you want to extract the contents.
After extraction, you can access the extracted files in the specified target directory.
Using third-party software (e.g., 7-Zip):

Install and open the 7-Zip software.
Navigate to the location of the WIM file within 7-Zip.
Double-click the WIM file to open it.
Extract the desired files by selecting them and choosing the extraction destination.
Using PowerShell commands:

Open PowerShell as an administrator.
Use the following command: 

	Mount-WindowsImage -ImagePath <path_to_wim_file> -Index <image_index> -Path <target_directory>

Replace `<path_to_wim_file>` with the location of the WIM file, `<image_index>` with the index number of the image you want to extract, and `<target_directory>` with the location where you want to extract the contents.
After extraction, the files will be available in the specified target directory.
Remember to adjust the commands and paths based on your specific file locations and requirements.

## I got the ISO from the USB creation toolkit:

ok so now you'll need to enter the following as an admin in cmd

    dism /Get-WimInfo /Wimfile:E:\sources\install.esd

<br>

    dism /Export-Image /SourceImageFile:X:path\to\install\esd/SourceIndex:1 /DestinationImageFile:X:path\to\destination\.wim /Compress:Max /CheckIntegrity

# LET'S GET STARTED

Component names start with amd64_Microsoft-Windows or x86 for 32 bit [legacy](https://www.windowslatest.com/2020/05/13/microsoft-is-phasing-out-windows-10-32-bit-support-for-oems/#:~:text=With%20an%20increase%20in%20the,for%20their%2032%2Dbit%20machines.)

add region and language settings to answer file, right click component 
`International-Core-WinPE`, select `Add Setting to Pass 1 windowsPE` and edit the following:

InputLocale: Your preferred default keyboard layout
SystemLocale: Your country or region
UILanguage: Windows language
UserLocale: PC location

to check the regional settings enter `dism /online /get-intl` in an admin cmd prompt

Expand component Microsoft-Windows-International-Core-WinPE__neutral, select SetupUILanguage; enter the lang.

Expand `Microsoft-Windows-International-Core-WinPE__neutral`, select `UserData`, set 
`AcceptEula` to `true`

Expand UserData, select ProductKey, add a generic product key:

Windows 10 Home Single Language: 

    7HNRX-D7KGG-3K4RQ-4WPJ4-YTDFH
    

Windows 10 Home: 

	TX9XD-98N7V-6WMQ6-BX7FG-H8Q99
    
Windows 10 Pro: 

    VK7JG-NPHTM-C97JM-9MPGT-3V66T
    
[More key's here](https://learn.microsoft.com/en-us/windows-server/get-started/kms-client-activation-keys)

Right click Setup > DiskConfiguration in Answer File pane, select Insert New Disk:

Select the disk you added in Answer File pane, set `DiskID` to be `0` and `WillWipeDisk` to `true`

Expand disk in Answer File pane, right click Create Partitions and select 
`Insert New CreatePartition` to create first partition repeat this step and create one more partition. UEFI / GPT based machines requiring at least four partitions; ***this will be discussed below.***

## MBR

Select a partition (CreatePartition) in Answer File pane, `set Order 1`, `Size 450`, `Type Primary`.

    System Reserved False   1   450 Primary
    Windows True    2   Leave empty Primary

right click `ModifyPartitions` and select `Insert New ModifyPartition`
Repeat this to create a `ModifyPartition` setting for each partition you've created.

    Active = True
    Format = NTFS
    Label = System
    Order = 1
    PartitionID = 1

    ModifyPartition 2 (Windows):
    Format = NTFS
    Label = Windows
    Letter = C
    Order = 2
    PartitionID = 2

Expand `ImageInstall` > `OSImage` component in Answer File pane, select `InstallTo`, set `DiskID = 0` and `PartitionID = 2` to tell Windows setup to install Windows on `partition 2`

## GPT

Select a partition (CreatePartition) in Answer File pane, set Order 1, Size 450, Type Primary.

    WinRE   False   1   450 Primary
    EFI False   2   100 EFI
    MSR False   3   16  MSR
    Windows True    4   Leave empty Primary

right click `ModifyPartitions` and select `Insert New ModifyPartition`
Repeat this to create a `ModifyPartition` setting for each partition you've created.
    
    Format = NTFS
    Label = WinRE
    Order = 1
    PartitionID = 1
    TypeID = DE94BBA4-06D1-4D40-A16A-BFD50179D6AC
    
<br>

    ModifyPartition 2 (EFI):
    Format = FAT32
    Label = System
    Order = 2
    PartitionID = 2
    
<br>

    ModifyPartition 3 (MSR):
    Order = 3
    PartitionID = 3
    
<br>

    ModifyPartition 4 (Windows):
    Format = NTFS
    Label = Windows
    Letter = C
    Order = 4
    PartitionID = 4

expand `ImageInstall` > `OSImage` component in Answer File pane, select `InstallTo`, set 
`DiskID = 0` and `PartitionID = 4` to tell Windows setup to install Windows on 
`partition 4`

## OOBE

add component Microsoft-Windows-LUA-settings_neutral to pass 2 and set it to `false` 

Add Microsoft-Windows-Security-SPP_Neutral and set skip realm (realm is old school for domains) to `1`

Add these to specialize

amd64_Microsoft-Windows-International-Core__neutral_31bf3856ad364e35_nonSxS

- Set locales and UI lang

amd64_Microsoft-Windows-Security-SPP-UX__neutral_31bf3856ad364e35_nonSxS

- Skip auto activation to true

amd64_Microsoft-Windows-Shell-Setup__neutral_31bf3856ad364e35_nonSxS

- Set the computer name and enter the product key

amd64_Microsoft-Windows-SQMApi__neutral_31bf3856ad364e35_nonSxS

- CEIPEnabled set to `0 `

add these to oobe system

amd64_Microsoft-Windows-Shell-Setup__neutral_31bf3856ad364e35_nonSxS

- registered owner to the account such as the username, would be the same username as in user data in pass 1 though out

autologin and password

- enabled set to `true`

- password `UABhAHMAcwB3AG8AcgBkAA==`

for oobe

- Hide EULA page set to true

- Hide OEM set to true

- Hide OnlineAccount set to true

- Hide Wireless set to true

ProtectYourPC (read more) value can be 1, 2 or 3:

    1 = Recommended (default) level of protection
    2 = Only updates are installed.
    3 = Automatic protection is disabled.


- SkipMachineOOBE set to true
- SkipUserOOBE set to true

- add user accounts > local accounts and insert an new LocalAccount

- set the names of these accounts to the ones you had set for oobe, group is Administrators. would be the same username as in user data in pass 1 though out

- Password set to `UABhAHMAcwB3AG8AcgBkAA==`

You can delete an unused component by selecting it and pressing DEL or right clicking it and selecting Delete

Validate answer file to check for possible errors (Tools > Validate Answer File); you may see deprecation warnings, but no errors; if so then you should be fine.

Save answer file as autounattend.xml wherever you had opened/saved; you may burn it inside the ISO or place it inside a USB.
