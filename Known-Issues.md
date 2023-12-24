| [FAQs](FAQs) > Known Issues |
|:--- 

- [Why Won't OGCS Upgrade? I Know There's a Later Version Released!](#why-wont-ogcs-upgrade-i-know-theres-a-later-version-released)
   - [ZIP Version Won't Detect Recent Release](#zip-version-wont-detect-recent-release)
- ["Page cannot be displayed" After Authorising OGCS To Access My Calendar](#page-cannot-be-displayed-after-authorising-ogcs-to-access-my-calendar)
- [Usage Limits Exceeded](#usage-limits-exceeded)
- [Anti-Virus False Positives](#anti-virus-false-positives)
   - [Cyclic Redundancy Checks - AKA "CRCs"](#cyclic-redundancy-checks---aka-crcs)
   - [Windows Defender SmartScreen Protected Your PC](#windows-defender-smartscreen-protected-your-pc)
- [Old Events Not Observing Daylight Saving](#old-events-not-observing-daylight-saving)
- [Outlook Spam/Junk Mail Interference](#outlook-spamjunk-mail-interference)

### Why Won't OGCS Upgrade? I Know There's a Later Version Released!
If the later version has only just been released, it is usually rolled out gradually over the course of a week. If you wish to upgrade more quickly, the setup file can be downloaded manually - see the wiki [Upgrading](Upgrading) section for more details.

If you are running a version of OGCS prior to v2.7.4.0, unfortunately GitHub [made a change](https://github.com/phw198/OutlookGoogleCalendarSync/issues/497) that broke the upgrade mechanism. You will need to [manually download at least v2.7.4](https://phw198.github.io/OutlookGoogleCalendarSync) for the upgrade process to work again.

#### ZIP Version Won't Detect Recent Release
GitHub made a [further breaking change](https://github.com/phw198/OutlookGoogleCalendarSync/issues/1711) (this doesn't affect the installed version of OGCS), that means a manual upgrade to at least v2.10.2 will be required for the release detection to work again.

### "Page cannot be displayed" After Authorising OGCS To Access My Calendar
:information_source: Also reported as directing to https://accounts.google.com/info/unknownerror and displaying "An error has occurred! Sorry, an error occurred. Please try again.".

This may happen if you have Google Chrome as your default browser and have previously accessed a website on `https://localhost` - something web developers or people in IT may do. To resolve this, there are several options available:
* Change the start of the URL from `https://` to `http://`
* Perform a hard refresh by pressing
   * `Ctrl+F5`, or
   * `F12` and then right-click the refresh button and `Hard Reload` or `Empty Cache and Hard Reload`
* At the start of the authorisation process, copy the URL out to 
   * an Incognito Chrome window (`Ctrl+Shift+N`)
   * a different browser

### Usage Limits Exceeded
Although Google do impose [usage limits](https://support.google.com/a/answer/2905486?hl=en-uk&hlrm=en), there appears to be [a bug](https://code.google.com/a/google.com/p/apps-api-issues/issues/detail?id=3363) related to events with multiple recipients with different email address domains. Therefore, if you are continually hitting this problem, try unchecking the sync attendees option.
```
Unable to add new entries into the Google Calendar. The following error occurred:
Google.Apis.Requests.RequestError
Calendar usage limits exceeded. [403](403)
Errors [
Message[Calendar usage limits exceeded.](Calendar-usage-limits-exceeded.) Location[ - ](---)  
Reason[quotaExceeded](quotaExceeded) Domain[usageLimits](usageLimits)
```

### Anti-Virus False Positives
<div align="center">:star2: <b>As of v2.7.3 OGCS executable files are now code-signed which, over time,<br/>
will help anti-virus software to trust it</b><sup>[1]</sup></b> :star2: </div>
<br/>

<sup>[1]</sup>However, a new certificate has to be purchased every year, which loses any reputation the previous certificate had built. This means there is a month or so each year of increased false positives whilst the reputation rebuilds on the new certificate. :disappointed: 

Some AV software may falsely report OGCS as a virus. This is likely due to OGCS accessing the Outlook address book to determine the email address of meeting attendees, which is required in order to sync them.

This being a spare-time project, there's no way I can submit every release of OGCS to every over-zealous AV vendor - support from the user community in doing so would be greatly appreciated :+1: 

False positive reporting links for some well known AV vendors:-
* [AVG](https://www.avg.com/submit-sample)
* [Avast](https://www.avast.com/false-positive-file-form.php)
* [Bitdefender](https://www.bitdefender.com/submit/)
* [F-Secure](https://www.f-secure.com/en/web/labs_global/submit-a-sample)
* [Kapersky](https://virusdesk.kaspersky.com/)
* [McAfee](https://kc.mcafee.com/corporate/index?page=content&id=KB85567)
* [Microsoft Defender](https://www.microsoft.com/wdsi/filesubmission/)
* [Norton](https://submit.norton.com/) - then click "Incorrectly Detected by Norton"
* [Symantec](https://symsubmit.symantec.com/#fp_tab) - then click "Clean Software Incorrectly Detected"

#### Cyclic Redundancy Checks - AKA "CRCs"
These are numbers unique to a file and can help prove that a file has not been tampered with since originally published. To confirm what has been downloaded has the same number:-
* Locate the file, eg `OGCS_Setup.exe` in Windows Explorer
* Right click the file and select `CRC SHA > CRC-32`
* To check an executable within a ZIP file
   * Open the ZIP file in Windows Explorer (don't extract it)
   * Right click the file and select `Properties` to view the CRC-32

#### Windows Defender SmartScreen Protected Your PC
![](https://user-images.githubusercontent.com/36067896/35723935-50ae0db0-07fc-11e8-9b61-4cde3e0b784e.png)

This is normally the Windows 10 Edge browser marking files that are downloaded from the internet (especially executable files) as blocked by default. To unblock your OGCS download:
1. For `Setup.exe` right-click the file and select `Properties`
1. In the bottom right hand corner, click the `Unblock` button.
1. Execute `Setup.exe`

If you are wanting to use the portable zip release, either double-click the `Windows Defender SmartScreen Unblock.ps1` file or follow these steps manually:
1. `Winkey+R` and type `powershell`
1. Change directory to the extracted files
`cd C:\my\extracted\files\directory`
1. `Get-ChildItem | Unblock-File`
1. Now run OGCS by double clicking the executable.

### Old Events Not Observing Daylight Saving
As per issue [239](https://outlookgooglecalendarsync.codeplex.com/workitem/239), [1728](https://github.com/phw198/OutlookGoogleCalendarSync/issues/1728), Outlook [may not recalculate the new time properly](https://support.microsoft.com/en-us/kb/931667). In this case, you need to re-open the problematic appointment(s), change the start time, change it back and then save it. This should force Microsoft to recalculate the time, accounting for DST, local to you.

### Outlook Spam/Junk Mail Interference
As per [Issue 1072](https://github.com/phw198/OutlookGoogleCalendarSync/issues/1072), holding a programmatic connection open with Outlook appears to interfere with its spam mechanism and the notification messages that display above suspect messages. To workaround this, a hidden option is available with OGCS, forcing it to disconnect from Outlook inbetween syncs:

1. Go to the `About` tab and double click on the path for "Config In" - this will open Windows Explorer
1. Close OGCS
1. In the Explorer window, find your `settings.xml` file and open in an editor
1. Find the `DisconnectOutlookBetweenSync` line and change the value from `false` to `true`
1. Save and start OGCS