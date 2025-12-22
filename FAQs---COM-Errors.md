| [FAQs](FAQs) > COM Errors |
|:---|

Unfortunately, these normally signify a problem with your local install of Microsoft Office (not OGCS) and often require some level of re-installation or registry fix. :unamused:

### Try OGCS v3.0

[Version 3 of OGCS](https://github.com/phw198/OutlookGoogleCalendarSync/discussions/1888) does not require an Outlook client at all. It's still being developed, but is unaffected by COM errors.

Otherwise, I've tried to collate some of the common fixes for Outlook COM related errors below. 

### Office Repair
For starters, it's a good idea to [perform an Office Repair](https://support.microsoft.com/en-us/office/repair-an-office-application-7821d4b6-7c1d-4205-aa0e-a6b40c5bb88b) and see if that improves things.


### Notes
:information_source: For any registry fixes, the CLSID for Outlook is `{0006F03A-0000-0000-C000-000000000046}`

:spiral_notepad: If there is no solution below for your particular error code, or the solution provided doesn't work, please 
1. [raise a Bug Report issue](https://github.com/phw198/OutlookGoogleCalendarSync/issues/new/choose) and 
1. [attach your `OGcalsync.log` file](Reporting-Problems#locating-your-ogcalsynclog-file).

# Error Codes
[0x80004002 - E_NOINTERFACE](#0x80004002---e_nointerface)  
[0x80004004 - E-Abort](#0x80004004---e-abort)  
[0x80004023](#0x80004023)  
[0x80010100 - RPC_E_SYS_CALL_FAILED](#0x80010100---rpc_e_sys_call_failed)  
[0x8002801D - TYPE_E_LIBNOTREGISTERED](#0x8002801d---type_e_libnotregistered)  
[0x8002802B - TYPE_E_ELEMENTNOTFOUND](#0x8002802b---type_e_elementnotfound)  
[0x80029C4A - TYPE__E__CANTLOADLIBRARY](#0x80029c4a---type__e__cantloadlibrary)  
[0x80040154 - REGDB_E_CLASSNOTREG](#0x80040154---regdb_e_classnotreg)  
[0x80040155 - Interface not Registered](#0x80040155---interface-not-registered)  
[0x800401F3 - CO_E_CLASSSTRING](#0x800401f3---co_e_classstring)  
[0x84120009](#0x84120009)

## 0x80004002 - E_NOINTERFACE 
> No such interface supported

[This](https://support.microsoft.com/en-us/help/2827747/missing-registry-information-can-cause-problems-with-the-outlook-objec) should be fixed with a simple [Office Repair](#office-repair).

## 0x80004004 - E-Abort
This often relates to Outlook either not being ready to service OGCS connecting to it, or your corporate policies are preventing connection. The error should now be avoidable from v2.6.0, which allows for a delayed startup of OGCS to help with the first issue, or enters a reduced functionality mode to avoid being blocked.

## 0x80004023
As per [Issue 160](https://outlookgooglecalendarsync.codeplex.com/workitem/160): 
> "It is actually an Office installer/uninstaller issue. I used to have Outlook 2010, and then upgraded to 2013. Unfortunately, Office did not uninstall some old registry when it upgraded. One was 64-bit the other was 32-bit. So I had to launch the 32-bit regedit and delete/rename the entry in: `HKEY_CLASSES_ROOT\CLSID\{0006F03A-0000-0000-C000-000000000046}`

## 0x80010100 - RPC_E_SYS_CALL_FAILED
If you are in a corporate Exchange environment and have recently changed your network Active Directory account password, check that you have also updated the cached password for your Exchange account in Outlook.

## 0x8002801D - TYPE_E_LIBNOTREGISTERED
This may happen if you have uninstalled Outlook 2013 and reinstalled an older version, or installed Lync 2013 alongside Outlook 2010. These types of situation [require registry fixes](#registry-fixes). One user reported needing to delete the registry keys and reinstall Office.

## 0x8002802B - TYPE_E_ELEMENTNOTFOUND
This is most likely due to a recent upgrade of Office. Try rebooting and then a [repair of Office](#office-repair). If that doesn't work and OGCS was working beforehand, reverting to a [system restore point](https://support.microsoft.com/en-gb/windows/use-system-restore-a5ae3ed9-07c4-fd56-45ee-096777ecd14e) before the Office upgrade may help - but if Office fails to upgrade itself properly again, you may find yourself with same problem again!

If still no luck, see if any other previously affected users on [Issue #999](https://github.com/phw198/OutlookGoogleCalendarSync/issues/999) can help or troubleshoot further.

## 0x80029C4A - TYPE__E__CANTLOADLIBRARY
This is likely due to a recent install, upgrade/patch or downgrade of Office. Try rebooting, a [repair of Office](#office-repair) and if still no luck, the following registry checks. 

### Search for Invalid Registry Key
If you have upgraded or downgraded the release of Office (eg from 2013 to 2016 and back again), the following is worth checking.

1. Go to `Start` > `Run` > Type `regedit` and press `Enter`. It will open the Windows Registry.
1. Click on `HKEY_CLASSES_ROOT` and press `Ctrl`+`F` to search for the Outlook CLSID: `{0006F03A-0000-0000-C000-000000000046}`
1. Find the result for the folder name matching the CLSID, likely `HKCR\CLSID\{0006F03A-0000-0000-C000-000000000046}`
1. Expand the folder and click on `TypeLib`. On the right-hand side you will see a default key entry which will be another CLSID - copy this CLSID for next step (eg `{00062FFF-0000-0000-C000-000000000046}`.
1. Now type `typelib` on your keyboard to navigate to `HKEY_CLASSES_ROOT\TypeLib`.
1. Click on the `TypeLib` folder and then press `Ctrl`+`F` and search for the other CLSID key which you copied in step 4.
1. Once you find the CLSID, expand it you will see one or more folders with a [version number](#outlook-version-numbers), eg `9.5`.
1. Expand each version number folder and all the sub-folders. Make sure you [know if you have 32-bit or 64-bit Office](https://www.howtogeek.com/288001/how-to-find-out-which-version-of-microsoft-office-youre-using/).
   1. For 32-bit Office, make sure you only have `Win32` folders and remove any `Win64` folders.
   1. For 64-bit Office, make sure you only have `Win64` folders and remove any `Win32` folders.
   1. For the correct folder, it will contain a `Default` key with a file path value - using Windows Explorer, check that this file path actually exists. If the file does not exist, delete the folder. 

For example, if `HKEY_CLASSES_ROOT\TypeLib\{00062FFF-0000-0000-C000-000000000046}\9.5\0\Win32` points to `C:\Program Files\Microsoft Office\Office15\MSOUTL.OLB` and that file does not exist, delete the registry key `Win32` folder.

Similarly, for Outlook 2016 64-bit, the configuration should appear as below with a valid path to `MSOUTL.OLB`:  
![image](https://raw.githubusercontent.com/phw198/OutlookGoogleCalendarSync/master/docs/images/wiki/msoutl-reg.png)

### General Registry Fixes
Finally, if you did not find any invalid registry keys, try each step in the [registry fixes](https://github.com/phw198/OutlookGoogleCalendarSync/wiki/FAQs---COM-Errors#registry-fixes) section below.

## 0x80040154 - REGDB_E_CLASSNOTREG
> Class not registered.

### "New Outlook" Client or No Outlook Client Installed
For those having "[upgraded](https://www.windowscentral.com/software-apps/windows-11/even-microsofts-ai-says-the-new-outlook-is-worse-than-mail-and-calendar-on-windows-11)" to the New Outlook, or don't have the Outlook client installed at all, a new version of OGCS is being developed that does not require the Outlook client.  
Take a look at early [releases of this version](https://github.com/phw198/OutlookGoogleCalendarSync/discussions/1888).

### Outlook Client Installed
Assuming you do actually have Outlook installed on the machine you are running OGCS from, then it would seem Outlook install is not registered properly.

📌 A verified fix has not been reported (aside from uninstalling Office and reinstalling) by affected users, so please do [report back](https://github.com/phw198/OutlookGoogleCalendarSync/issues/new) if the below makes any difference or you find another solution.
1. Open a cmd window as Administrator (right-click, run-as)
1. `cd c:\windows\Microsoft.NET\Framework64\v2.0.50727`
1. `regasm <path-to-OGCS>\Microsoft.Office.Interop.Outlook.DLL`  
eg `regasm %LOCALAPPDATA%\OutlookGoogleCalendarSync\app-2.8.0-beta\Microsoft.Office.Interop.Outlook.DLL`

Alternatively, try the new [OGCS release that does not require the Outlook client](https://github.com/phw198/OutlookGoogleCalendarSync/discussions/1888).

## 0x80040155 - Interface not Registered
This can be a particularly nasty problem.  
If the following steps don't work or you are unable to implement them, and if you run the 64-bit version of Office, it may be worth simply [trying the 64-bit release](Install-Guide#64-bit-version) of OGCS.  

**Register Ole32.dll**  
Make sure part of Microsoft Office (the `Ole32.dll` file that is located in the `%windir%\System32` folder) is registered correctly in the Windows registry:
1. Click `Start`, and then type `Command Prompt`, in appeared list, right-click `Command Prompt` and select `Run as Administrator`
1. In Command Prompt window type the following command and press Enter
   * For 32 bit Windows: `regsvr32.exe %windir%\System32\Ole32.dll`
   * For 64 bit Windows: `%systemroot%\SysWoW64\regsvr32.exe %windir%\SysWoW64\Ole32.dll`
1. In the `RegSvr32` dialog box, click `OK`.

Then [follow the 3 steps through below](#1-fix-the-interface) from ["Fix the Interface"](#1-fix-the-interface) to ["Ensure MSOUTL.LIB is Registered"](#3-ensure-msoutllib-is-registered) (the final step usually being the most important).

## 0x800401F3 - CO_E_CLASSSTRING
> Invalid class string

This is usually seen in combination with a subsequent second error. If a simple reboot and/or [Office Repair](#office-repair) doesn't stop the error, follow the guidance for fixing the second COM error reported.

## 0x84120009
> Cannot complete the operation. You are not connected.

This was reported to be fixed in [Issue #514](https://github.com/phw198/OutlookGoogleCalendarSync/issues/514) with a reinstall of Outlook.

# Registry Fixes
Step through the following sections.  
:floppy_disk: It is always wise to [backup your Windows registry](https://support.microsoft.com/en-gb/help/322756/how-to-back-up-and-restore-the-registry-in-windows) before making any manual changes.

### Outlook Version Numbers
Use this table as a reference as guided in the following sections.  

|Outlook|Version|
|:---|:---:|
|Outlook 2003|9.2|
|Outlook 2007|9.3|
|Outlook 2010|9.4|
|Outlook 2013|9.5|
|Outlook 2016, 2019, M365|9.6|

## 1. Fix the Interface
1. Access the Windows Registry Editor via `Start` > `Run` > Type `Cmd` and `Enter` > Type `RegEdt32` and `Enter`.
1. Navigate to each of the keys that exist (depends on if using the 32 or 64 bit version of Outlook/Windows):
   * `HKEY_CLASSES_ROOT\Interface\{00063001-0000-0000-C000-000000000046}\TypeLib`
   * `HKEY_LOCAL_MACHINE\SOFTWARE\Classes\WOW6432Node\Interface\{00063001-0000-0000-C000-000000000046}\TypeLib`
   * `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Classes\Interface\{00063001-0000-0000-C000-000000000046}\TypeLib`
1. Find a `(Default)` entry with the value `{00062FFF-0000-0000-C000-000000000046}`
1. Compare and correct the `Version` value against the [Outlook version numbers](#outlook-version-numbers) table.

## 2. Fix the TypeLib
1. Navigate to `HKEY_CLASSES_ROOT\TypeLib\{00062FFF-0000-0000-C000-000000000046}`
1. Delete the version keys (e.g. `9.5`) for any version of Outlook that is **not installed** on your system, based on the [version table provided](#outlook-version-numbers). 
   * For example, if you are not using Outlook 2013 then remove the `9.5` entry. If you are not using Outlook 2010 then remove the the `9.4` entry. 
   * **DO NOT DELETE** the entry for the version that was specified in the last step of the previous [fix the interface](#1.fix-the-interface) section.

## 3. Ensure `MSOUTL.LIB` is Registered

1. In the previous [fix the typelib](#2-fix-the-typelib) section, make sure that the registry key value ending with `MSOUTL.OLB` is pointing to a valid file location. The key location should be something like `HKEY_CLASSES_ROOT\TypeLib\{00062FFF-0000-0000-C000-000000000046}\9.6\0\Win64`
    1. Also make sure the case in the registry key value fully matches the actual directory path - for example `..\root\..` vs `..\Root\..`
1. We now need to make sure that file is properly registered.
    1. Download [regtlibv12.exe](https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/regtlibv12.exe) to your computer
    1. Go the Windows Start Menu and type `cmd`.
    1. In the search results, **right-click** `cmd.exe` and select `Run as Administrator...`
    1. Change directory to where you downloaded `regtlibv12.exe`, eg: `cd %USERPROFILE%\Downloads`
    1. Execute the following command, where `<msoutl.olb file>` is the value taken from step #1:  
`regtlibv12.exe "<msoutl.olb file>"`.  
For example:  
`regtlibv12.exe "C:\Program Files\Microsoft Office\root\Office16\MSOUTL.OLB"`
1. Run OGCS.