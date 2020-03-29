| FAQs |
|:---|

## Other FAQ Pages
- [Why am I getting Outlook security pop-ups?](FAQs---Outlook-Security)
- [OGCS just crashes with a strange error code / COM errors](FAQs---COM-Errors)  
- [Is OGCS Free?](https://github.com/phw198/OutlookGoogleCalendarSync/wiki/Is-OGCS-Free%3F)  

## FAQs on this Page
- [Why isn't it finding any Outlook calendar items?](#why-isnt-it-finding-any-outlook-calendar-items)
- [Why can't I sync more than 1 year past or future?](#why-cant-i-sync-more-than-1-year-past-or-future)
- [What does the "Merge with existing entries" option do?](#what-does-the-merge-with-existing-entries-option-do)
- [Why am I getting duplicates created?](#why-am-i-getting-duplicates-created)
- [Why are my meeting attendees getting notified of updates to Events in Google?!](#why-are-my-meeting-attendees-getting-notified-of-updates-to-events-in-google)
- [Why am I the meeting organiser for all events?](#why-am-i-the-meeting-organiser-for-all-events)
- [How do I wipe/reset the configuration?](#how-do-i-wipereset-the-configuration)

Known Issues
- [Why Won't OGCS Upgrade? I Know There's a Later Version Released!](#why-wont-ogcs-upgrade-i-know-theres-a-later-version-released)
- ["Page cannot be displayed" After Authorising OGCS To Access My Calendar](#page-cannot-be-displayed-after-authorising-ogcs-to-access-my-calendar)
- [Copied Outlook Appointments Cause Unexpected Deletions](#copied-outlook-appointments-cause-unexpected-deletions)
- [Usage Limits Exceeded](#usage-limits-exceeded)
- [Anti-Virus False Positives](#anti-virus-false-positives)
- [Windows Defender SmartScreen Protected Your PC](#windows-defender-smartscreen-protected-your-pc)
- [Old Events Not Observing Daylight Saving](#old-events-not-observing-daylight-saving)

### Why isn't it finding any Outlook calendar items?
<a href="https://raw.githubusercontent.com/phw198/OutlookGoogleCalendarSync/master/docs/images/wiki/outlook_date_format.png"><img src="https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/images/wiki/outlook_date_format.png" align="right" width="200px" /></a>  

This is normally due to being in a non UK or US timezone which may use a less common date-time format. Try experimenting with different date formats under `Settings > Outlook > Regional Date Formats` or even [custom date formats](https://msdn.microsoft.com/en-us/library/az4se3k1%28v=vs.90%29.aspx) such as `dd-MMM-yyyy HH:mm`. 

:memo: Normally including seconds and/or `AM`/`PM` make things worse, but worth experimenting with everything!

Then click the `Test` button to check the expected number of items are now returned. If the test is returning items but the sync is not, check the Outlook category filter to make sure you aren't inadvertently filtering everything out!

If it _still_ doesn't work, check if you have an "Archive" folder configured in Outlook (this happens when you open a .pst file) - it might be that OGCS is syncing with a calendar folder inside here. If so, temporarily close the archive, configure OGCS against the main account calendar and then reopen the archive.

### Why can't I sync more than 1 year past or future?
This is often a misunderstanding of what OGCS will sync. If there are recurring appointments that _span_ the date range being synced, then the _whole_ recurring series will be synced. So, for example, a series that started 20 years ago and has no end date would still be synced. The only caveats are that:  
1. if the recurring series has an exception that falls outside of the synced date range, these will not be included; and  
1. if the recurring series repeats annually, then the _month_ it occurs must fall within the synced date range

If you are looking to sync years and years of calendar, then more likely a one off manual [export](https://support.google.com/calendar/answer/37111?hl=en-GB) to `.ics` and [import](https://calendar.google.com/calendar/r/settings/export) is what you're after.

### What does the "Merge with existing entries" option do?
This will preserve calendar events that were not created by this tool, or are not related to the content you are syncing, you can select this option to stop the tool deleting them.  

However, it's recommended to sync to a dedicated calendar (contains no other items) if at all possible.

### Why am I getting duplicates created?
This may be because you have migrated from a different tool to this one, or used an earlier version of it which had a known issue with recurrent events. Please ensure you have `Disable deletions` **un**checked.
If you have `Merge with existing entries` checked, then only items that you have deleted in the source calendar (eg Outlook) will be deleted in the target calendar (e.g. Google).

### Why are my meeting attendees getting notified of updates to Events in Google?!
Unfortunately, this is nothing OGCS is doing, but several reports of it have been made. It would appear from several similar postings on Google's forums ([here](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=0ahUKEwihqoj_-LbKAhUF7HIKHV35CxoQFggzMAI&url=https%3A%2F%2Fproductforums.google.com%2Fforum%2F%23!msg%2Fcalendar%2F6ACPsXS-THY%2FgWIMNbSfWrAJ&usg=AFQjCNFMiyAjsabDJnRw9goP7Hvv6An2xg&sig2=quHjK_CYSAuEV-rdd-cxFw) and [here](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwihqoj_-LbKAhUF7HIKHV35CxoQFgggMAA&url=http%3A%2F%2Fproductforums.google.com%2Fd%2Ftopic%2Fcalendar%2F6ACPsXS-THY&usg=AFQjCNGK2O1Bm8KrgQStnKPxmx8lQSAduQ&sig2=YzdE8mE8X0Njhopx8rq2Rg)), that this was an issue that plagued it's own original calendar sync tool...but was never resolved.

In response to this, from v2.6.2, by default OGCS will append ".ogcs" to the email address of the meeting attendees. By "cloaking" the real email address in this way, if Google _does_ attempt to send out unsolicited email, it will be undeliverable. The side effect of this is you may notice undeliverable notifications in your Gmail (evidence the cloaking has prevented the email reaching the meeting attendees).

Of course, you could also completely turn off synchronisation of attendees in the settings of OGCS.

:pushpin: If you were syncing attendees prior to v2.6.2 and wish to now cloak them, it is recommended to force this change for _all_ you events by pressing the `Shift` key whilst clicking the `Sync` button.

:warning: If you delete an event with uncloaked attendees through your mobile Calendar app, this will also automatically notify the attendees! Additionally, in the Google web calendar, when manually deleting an event with attendees it will prompt "Would you like to send cancellation emails to Google Calendar guests?", and even selecting "Do not send", it will send them anyway! This is not something OGCS has any control over beyond the aforementioned cloaking.

### Why am I the meeting organiser for all events?
Even though you may not be the organiser in source calendar, you will find you _are_ the meeting organiser in the target calendar. This is a limitation of the Google API - the organiser must be the person who created the event (which is you through OGCS).

### How do I wipe/reset the configuration?
If you wish to reset your configuration, so you can start the application as though it's a fresh install:-
1. Click the Settings tab, and then Application Behaviour
1. Click the `Open Log` button (this will open Windows Explorer)
1. Close OGCS
1. In the Windows Explorer window, select the `settings.xml` file and delete or rename it.
1. Restart OGCS

## Known Issues
### Why Won't OGCS Upgrade? I Know There's a Later Version Released!
If you are running a version of OGCS prior to v2.7.4.0, unfortunately GitHub [made a change](https://github.com/phw198/OutlookGoogleCalendarSync/issues/497) that broke the upgrade mechanism. You will need to [manually download at least v2.7.4](https://phw198.github.io/OutlookGoogleCalendarSync) for the upgrade process to work again.

### "Page cannot be displayed" After Authorising OGCS To Access My Calendar
This may happen if you have Google Chrome as your default browser and have previously accessed a website on `https://localhost` - something web developers or people in IT may do. To resolve this, there are several options available:
* Change the start of the URL from `https://` to `http://`
* Perform a hard refresh by pressing
   * `Ctrl+F5`, or
   * `F12` and then right-click the refresh button and `Hard Reload` or `Empty Cache and Hard Reload`
* At the start of the authorisation process, copy the URL out to 
   * an Incognito Chrome window (`Ctrl+Shift+N`)
   * a different browser

### Copied Outlook Appointments Cause Unexpected Deletions
When two-way sync is configured and an already synced Outlook appointment is copied (either by `Ctrl+C`&`Ctrl+V` or `Ctrl`+`Click and drag`), **OGCS must be running in the background**. If it is not, deletions of the both the original and copied calendar entries will propagate across both Google and Outlook.

Update: For some users it may not be possible to have OGCS always running in the background, so some [VBA code has been provided instead](https://github.com/phw198/OutlookGoogleCalendarSync/tree/outlook-vba) that runs natively inside Outlook. 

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
will help anti-virus software to trust it and thus render the following information obsolete</b> :star2: </div>
<br/>

Some AV software may falsely report OGCS as a virus. This is likely due to OGCS accessing the Outlook address book to determine the email address of meeting attendees, which is required in order to sync them.

This being a spare-time project, there's no way I can submit every release of OGCS to every over-zealous AV vendor - support from the user community in doing so would be greatly appreciated :+1: 

False positive reporting links for some well known AV vendors:-
* [AVG](https://www.avg.com/submit-sample)
* [Avast](https://www.avast.com/false-positive-file-form.php)
* [Bitdefender](https://www.bitdefender.com/submit/)
* [F-Secure](https://www.f-secure.com/en/web/labs_global/submit-a-sample)
* [Kapersky](https://virusdesk.kaspersky.com/)
* [McAfee](https://kc.mcafee.com/corporate/index?page=content&id=KB85567)
* [Symantec](https://submit.symantec.com/false_positive/) / [Norton](https://support.norton.com/sp/en/uk/home/current/solutions/kb20100222230832EN_EndUserProfile_en_us)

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
As per [Issue 239](https://outlookgooglecalendarsync.codeplex.com/workitem/239), it appears [Outlook may not recalculate the new time properly](https://support.microsoft.com/en-us/kb/931667). In this case, you need to re-open the problematic appointment(s), change the start time, change it back and then save it.