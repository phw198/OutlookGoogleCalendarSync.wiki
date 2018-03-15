| [FAQs](FAQs) > COM Errors |
|:---|

Unfortunately, these normally signify a problem with your local install of Microsoft Office (not OGCS) and often require some level of re-installation or registry fix. :unamused:

Here we've tried to collate some of the common fixes. 

### Office Repair
For starters, it's never a bad idea to perform an Office Repair and see if that improves things:-
- Open Control Panel and "Uninstall a Program"
- Select the "Microsoft Office" program and click "Change"
- Select "Quick Repair" and click "Repair"
- Start OGCS

### Notes
:information_source: For any registry fixes, the CLSID for Outlook is `{0006F03A-0000-0000-C000-000000000046}`

:spiral_notepad: If there is no solution below for your particular error code, or the solution provided doesn't work, please 
1. [raise an issue](https://github.com/phw198/OutlookGoogleCalendarSync/issues/new) and 
1. [attach your `OGcalsync.log` file](Reporting-Problems#locating-your-ogcalsynclog-file).

## 0x80004002 - E_NOINTERFACE 
> No such interface supported

This should be fixed with a simple [Office Repair](https://support.microsoft.com/en-us/help/2827747/missing-registry-information-can-cause-problems-with-the-outlook-objec).

## 0x80004004 - E-Abort
This often relates to Outlook either not being ready to service OGCS connecting to it, or your corporate policies are preventing connection. The error should now be avoidable from v2.6.0, which allows for a delayed startup of OGCS to help with the first issue, or enters a reduced functionality mode to avoid being blocked.

## 0x80004023
As per [Issue 160](https://outlookgooglecalendarsync.codeplex.com/workitem/160): 
> "It is actually an Office installer/uninstaller issue. I used to have Outlook 2010, and then upgraded to 2013. Unfortunately, Office did not uninstall some old registry when it upgraded. One was 64-bit the other was 32-bit. So I had to launch the 32-bit regedit and delete/rename the entry in: `HKEY_CLASSES_ROOT\CLSID{0006F03A-0000-0000-C000-000000000046}`

## 0x80010100 - RPC_E_SYS_CALL_FAILED
If you are in a corporate Exchange environment and have recently changed your network Active Directory account password, check that you have also updated the cached password for your Exchange account in Outlook.

## 0x8002801D - TYPE_E_LIBNOTREGISTERED
This may happen if you have uninstalled Outlook 2013 and reinstalled an older version, or installed Lync 2013 alongside Outlook 2010. These types of situation [require registry fixes](https://www.fieldstonsoftware.com/support/support_gsyncit_2013.shtml). One user reported needing to delete the registry keys and reinstall Office.

## 0x80029C4A - TYPE__E__CANTLOADLIBRARY
This is likely due to a recent install or upgrade/patch of office. Try rebooting. If still no luck, try a repair of Office. Finally, this [registry fix](http://social.technet.microsoft.com/wiki/contents/articles/18919.c-ppt-to-pdf-unable-to-cast-com-object-of-type-microsoft-office-interop-powerpoint-applicationclass-to-interface-type-microsoft-office-interop-powerpoint-application.aspx).

## 0x80040154 - REGDB_E_CLASSNOTREG
Class not registered. Assuming you do actually have Outlook installed on the machine you are running OGCS from(!), then it would seem Outlook is not registered properly. 
1. Open a cmd window as Administrator (right-click, run-as)
1. `cd c:\windows\Microsoft.NET\Framework\v2.0.50727`
1. `regasm <path-to-OGCS>\Microsoft.Office.Interop.Outlook.DLL`

## 0x80040155 - Interface not Registered
This can be a particularly nasty problem. Follow through the steps:
1. http://synqit.com/0x80040155-error-howto
1. Step 1 at https://www.fieldstonsoftware.com/support/support_gsyncit_8002801D.shtml
1. In the previous steps, make sure that the registry key value ending with `MSOUTL.OLB` is pointing to a valid file location.
1. We now need to make sure that file is properly registered.
    1. Download [regtlibv12.exe](https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/regtlibv12.exe) to your computer
    1. Go the Windows Start Menu and type `cmd`.
    1. In the search results, **right-click** `cmd.exe` and select `Run as Administrator...`
    1. Change directory to where you downloaded `regtlibv12.exe`, eg: `cd %USERPROFILE%\Downloads`
    1. Execute the following command, where `<msoutl.olb file>` is the value taken from step #3:  
`regtlibv12.exe "<msoutl.olb file>"`.  
For example:  
`regtlibv12.exe "C:\Program Files\Microsoft Office\root\Office16\MSOUTL.OLB"`
1. Run OGCS.

## 0x800401F3 - CO_E_CLASSSTRING
> Invalid class string

This is usually seen in combination with [0x80004002](#0x80004002---e_nointerface), so apply the same solution.
