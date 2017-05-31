| FAQs |
|:---|

## Other FAQ Pages
- [OGCS just crashes with a strange error code / COM errors](FAQs---COM-Errors)  

## FAQs on this Page
- [What does the "Merge with existing entries" option do?](#what-does-the-merge-with-existing-entries-option-do)
- [Why am I getting duplicates created?](#why-am-i-getting-duplicates-created)
- [Why are my meeting attendees getting notified of updates to Events in Google?!](#why-are-my-meeting-attendees-getting-notified-of-updates-to-events-in-google)
- [What is this security pop-up I keep getting?](#what-is-this-security-pop-up-i-keep-getting)
- [How do I wipe/reset the configuration?](#how-do-i-wipereset-the-configuration)
- [Why isn't it finding any Outlook calendar items?](#why-isn't-it-finding-any-Outlook-calendar-items)

Known Issues
- [Usage Limits Exceeded](#usage-limits-exceeded)
- [Old Events Not Observing Daylight Saving](#old-events-not-observing-daylight-saving)

### What does the "Merge with existing entries" option do?
This will preserve calendar events that were not created by this tool, or are not related to the content you are syncing, you can select this option to stop the tool deleting them.  
However, it's recommended to sync to a dedicated calendar (contains no other items) if at all possible.

### Why am I getting duplicates created?
This may be because you have migrated from a different tool to this one, or used an earlier version of it which had a known issue with recurrent events. Please ensure you have `Disable deletions` **un**checked.
If you have `Merge with existing entries` checked, then only items that you have deleted in the source calendar (eg Outlook) will be deleted in the target calendar (e.g. Google).

### Why are my meeting attendees getting notified of updates to Events in Google?!
Unfortunately, this is nothing OGCS is doing, but several reports of it have been made. It would appear from several similar postings on Google's forums ([here](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=0ahUKEwihqoj_-LbKAhUF7HIKHV35CxoQFggzMAI&url=https%3A%2F%2Fproductforums.google.com%2Fforum%2F%23!msg%2Fcalendar%2F6ACPsXS-THY%2FgWIMNbSfWrAJ&usg=AFQjCNFMiyAjsabDJnRw9goP7Hvv6An2xg&sig2=quHjK_CYSAuEV-rdd-cxFw) and [here](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwihqoj_-LbKAhUF7HIKHV35CxoQFgggMAA&url=http%3A%2F%2Fproductforums.google.com%2Fd%2Ftopic%2Fcalendar%2F6ACPsXS-THY&usg=AFQjCNGK2O1Bm8KrgQStnKPxmx8lQSAduQ&sig2=YzdE8mE8X0Njhopx8rq2Rg)), that this was an issue that plagued it's own original calendar sync tool...but was never resolved.

It's not clear why it only affects some people's accounts, but **as a workaround you can turn off synchronisation of attendees** in the settings of OGCS.

Be aware, if you delete an event with attendees through your mobile Calendar app, this will also automatically notify the attendees! This is not something OGCS has control over.

Note, you may notice that you are the meeting organiser within the the Google event, but you are not the organiser in Outlook. This is a limitation of the Google API - the organiser must be the person who created the event (which is you through OGCS).

### What is this security pop-up I keep getting?
This is a feature of Outlook trying to prevent against malware programmatically changing things. 

**With Outlook 2003** the options are limited (unless affected users would like to club together to fund purchase of $250 redistributable [Outlook Redemption](http://www.dimastr.com/redemption/download.htm) to be included in this tool :-)
However, there are some [third party tools](Install-Guide#security-alert-suppression) you can install which may help.

**On Outlook 2007 and newer**, you can also choose `Outlook Options > Trust Center > Programmatic Access` and change the setting here to either `Warn...when antivirus is out of date` (preferable) or `Never warn`.

If these options are disabled, then you need to [start Outlook with administrative privileges](http://www.slipstick.com/developer/change-programmatic-access-options).

### How do I wipe/reset the configuration?
If you wish to reset your configuration, so you can start the application as though it's a fresh install:-
1. Click the Settings tab, and then Application Behaviour
1. Click the `Open Log` button (this will open Windows Explorer)
1. Close OGCS
1. In the Windows Explorer window, select the `settings.xml` file and delete or rename it.
1. Restart OGCS

### Why isn't it finding any Outlook calendar items?
This is normally due to being in a non UK or US timezone which may use a less common date-time format. Try experimenting with different date formats under `Settings > Outlook > Regional Date Formats`.
If that doesn't work, check if you have an "Archive" folder configured in Outlook (this happens when you open a .pst file) - it might be that OGCS is syncing with a calendar folder inside here. If so, temporarily close the archive, configure OGCS against the main account calendar and then reopen the archive.

## Known Issues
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

### Old Events Not Observing Daylight Saving
As per [Issue 239](https://outlookgooglecalendarsync.codeplex.com/workitem/239), it appears [Outlook may not recalculate the new time properly](https://support.microsoft.com/en-us/kb/931667). In this case, you need to re-open the problematic appointment(s), change the start time, change it back and then save it.