| [FAQs](FAQs) > COM Errors |
|:---|

Unfortunately, these normally signify a problem with your local install of Microsoft Office (not OGCS) and often require some level of re-installation or registry fix. :unamused:

Here we've tried to collate some of the common fixes.

:information_source: For any registry fixes, the CLSID for Outlook is `{0006F03A-0000-0000-C000-000000000046}`

:spiral_notepad: If there is no solution below for your particular error code, or the solution provided doesn't work, please 
1. [raise an issue](https://github.com/phw198/OutlookGoogleCalendarSync/issues/new) and 
1. [attach your `OGcalsync.log` file](Reporting-Problems#locating-your-ogcalsynclog-file).

## 0x8002801D - TYPE_E_LIBNOTREGISTERED
This may happen if you have uninstalled Outlook 2013 and reinstalled an older version, or installed Lync 2013 alongside Outlook 2010. These types of situation [require registry fixes](https://www.fieldstonsoftware.com/support/support_gsyncit_2013.shtml).

## 0x80029C4A - TYPE__E__CANTLOADLIBRARY
This is likely due to a recent install or upgrade/patch of office. Try rebooting. If still no luck, try a repair of Office. Finally, this [registry fix](http://social.technet.microsoft.com/wiki/contents/articles/18919.c-ppt-to-pdf-unable-to-cast-com-object-of-type-microsoft-office-interop-powerpoint-applicationclass-to-interface-type-microsoft-office-interop-powerpoint-application.aspx).

## 0x80004004 - E-Abort
This occurs just after the splash screen. Instead of using the installer, try downloading the portable ZIP version and running straight from the extracted folder.

## 0x80004023
As per [Issue 160](https://outlookgooglecalendarsync.codeplex.com/workitem/160): 
> "It is actually an Office installer/uninstaller issue. I used to have Outlook 2010, and then upgraded to 2013. Unfortunately, Office did not uninstall some old registry when it upgraded. One was 64-bit the other was 32-bit. So I had to launch the 32-bit regedit and delete/rename the entry in: `HKEY_CLASSES_ROOT\CLSID{0006F03A-0000-0000-C000-000000000046}`

## 0x80040154 - REGDB_E_CLASSNOTREG
Class not registered. Assuming you do actually have Outlook installed on the machine you are running OGCS from(!), then it would seem Outlook is not registered properly. 
1. Open a cmd window as Administrator (right-click, run-as)
1. `cd c:\windows\Microsoft.NET\Framework\v2.0.50727`
1. `regasm <path-to-OGCS>\Microsoft.Office.Interop.Outlook.DLL`

## 0x80040155 - Interface not Registered
[Under investigation](https://github.com/phw198/OutlookGoogleCalendarSync/issues/220).