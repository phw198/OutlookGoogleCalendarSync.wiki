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
- [The Application Looks Blurry on a 4k Monitor](#the-application-looks-blurry-on-a-4k-monitor)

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
When either attempting to run the installer or the portable application executable, you may be faced with this alert:-
<img width="532" height="241" alt="image" src="https://github.com/user-attachments/assets/44c20804-f148-4c5f-83a0-a9bd387f010e" />

Don't worry, this is normally the Windows Edge browser marking files that are downloaded from the internet (especially executable files) as blocked by default. 

To unblock your **installer download**:
1. For `OGCS_Setup.exe` you may be able to simply click `More info` and then `Run Anyway`  
:closed_lock_with_key: You can confirm the file is authentic and safe as it will show the publishers name  
<img width="400" alt="image" src="https://github.com/user-attachments/assets/ccd66aa1-56e4-4b45-a182-5369e283969e" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/a873026f-104c-40c7-b4f5-8e6843e35df4" />

2. If not, right-click the `OGCS_Setup.exe` file and select `Properties`
3. In the bottom right hand corner, click the `Unblock` checkbox and then `OK`.  
:closed_lock_with_key: You can confirm the file is authentic and safe as it will have been "signed" by the developer  
<img height="450" alt="image" src="https://github.com/user-attachments/assets/f4ed3069-0d4b-41cf-94f2-cba7047e1215" />
<img height="450" alt="image" src="https://github.com/user-attachments/assets/53308c2c-5e70-4887-9400-3c90b9c70734" />

4. Execute `OGCS_Setup.exe`

To unblock the **portable zip release**:-
1. After extracting the zip file contents, right-click the `OutlookGoogleCalendarSync.exe` file, select `Properties` and then check `Unblock` as per the above image
1. If there is still a problem, try unblocking _all_ the extracted files. The fastest way to achieve this is:-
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

### The Application Looks Blurry on a 4k Monitor

Currently, the best workaround is likely: 
1. Right-click the `outlookgooglecalendarsync.exe` file and select `Properties`
2. Click the `Compatibility` tab and then the `Change high DPI settings` button
3. Check "Override high DPI scaling behaviour. Scaling performed by:" and select `Application`

<img width="408" height="497" alt="Image" src="https://github.com/user-attachments/assets/3ecfd395-ee87-4e53-9d94-da129c29663b" />