|Install Guide|
|:---|

There are two options for installing this synchronisation tool:- 
- [Install](#install-setupexe)
- [Unzip](#unzip-portablezip)

:floppy_disk: Find the install files in the `Assets` section at the bottom of each release in the [Releases](../releases) page.

### Install (setup.exe)
:white_check_mark: Automatically checks for new versions and updates  
:white_check_mark: Uninstall via Control Panel and Add/Remove programs  
:negative_squared_cross_mark: Cannot be portable  
:negative_squared_cross_mark: Cannot choose install location  
:negative_squared_cross_mark: Anti-virus may cause problems

### Unzip (portable.zip)
:white_check_mark: No install required  
:white_check_mark: Can be portable (eg USB stick)  
:negative_squared_cross_mark: Manual uninstall  

1. Unzip the file to a location of your choice
1. Run the extracted `outlookgooglecalendarsync.exe` file to start the sync tool  

⭐ It may be necessary to <a href="https://github.com/phw198/OutlookGoogleCalendarSync/wiki/Known-Issues#windows-defender-smartscreen-protected-your-pc">unblock downloaded files</a> so Windows Defender SmartSceen doesn't prevent running the application.

## 64-bit Version

If the 64-bit version of Office and the Outlook client is installed, it may be worth using the 64-bit version of OGCS also.  
This is not normally necessary, but has been [reported](https://github.com/phw198/OutlookGoogleCalendarSync/issues/2141) to resolve `0x80040155 - Interface not Registered`.

1. Locate the 64-bit Portable ZIP file in the `Assets` section of the [release](../releases), eg `Portable_OGCS_v2.11.6-64bit.zip`
1. Download the ZIP file
1. Either extract and run as per a standard portable release; or
1. Extract the `outlookgooglecalendarsync.exe` file and [apply as a hotfix](Reporting-Problems#applying-a-hotfix) to a 32-bit version already installed.

## Configuration
There are several guides out there that have kindly written this up:
* [How To Geek](http://www.howtogeek.com/225489/how-to-sync-your-google-calendar-with-outlook)
* [WikiHow](http://www.wikihow.com/Sync-Google-Calendar-with-Outlook#Syncing_Between_Outlook_and_Google_sub)
* [Aranzulla](https://www.aranzulla.it/come-sincronizzare-google-calendar-con-outlook-927638.html) (Italian)

## Security Alert Suppression
Getting plagued by the Outlook security pop-up? Check your [Outlook security settings](FAQs---Outlook-Security).

![Outlook security pop-up](https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/images/wiki/oom_security_popup.png)
