| FAQs |
|:---|

## Other FAQ Pages
- [Why am I getting Outlook security pop-ups?](FAQs---Outlook-Security)
    - As per notification "Your Outlook security settings may not be optimal"
- [OGCS just crashes with a strange error code / COM errors](FAQs---COM-Errors)  
- [Resolving Outlook error messages](Resolving-Outlook-Error-Messages)  
- [Known Issues](Known-Issues)  
- [Is OGCS Free?](Is-OGCS-Free%3F)

## FAQs on this Page
- [Why isn't it finding any Outlook calendar items?](#why-isnt-it-finding-any-outlook-calendar-items)
- [Why can't I sync more than 1 year past or future?](#why-cant-i-sync-more-than-1-year-past-or-future)
- [Why the restriction on sync schedule?](#why-the-restriction-on-sync-schedule)
- [Why is Outlook freezing/becoming unresponsive when OGCS syncs?](#why-is-outlook-freezingbecoming-unresponsive-when-ogcs-syncs)
    - [Repairing a corrupted Outlook data file](#repairing-a-corrupted-outlook-data-file)
- [What does the "Merge with existing entries" option do?](#what-does-the-merge-with-existing-entries-option-do)
- [Why am I getting duplicates created?](#why-am-i-getting-duplicates-created)
    - [Duplicates due to colour/category exclusion](#duplicates-due-to-colourcategory-exclusion)
- [Why Am I getting undeliverable notifications from Google for recipients \*\*\*@\*\*\*.ogcs](#why-am-i-getting-undeliverable-notifications-from-google-for-recipients-ogcs)
- [Why are my meeting attendees getting notified of updates to Events in Google?!](#why-are-my-meeting-attendees-getting-notified-of-updates-to-events-in-google)
- [Why am I the meeting organiser for all events?](#why-am-i-the-meeting-organiser-for-all-events)
- [How do I wipe/reset the configuration?](#how-do-i-wipereset-the-configuration)
- [Why does OGCS need to run on a PC?](#why-does-ogcs-need-to-run-on-a-pc)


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


### Why the restriction on sync schedule?
As per the [User Guide](https://phw198.github.io/OutlookGoogleCalendarSync/guide/syncoptions#when), scheduled syncs are restricted to a maximum frequency of 15 minutes, or 120 minutes if Push Sync is also enabled. This is to encourage a type of fair usage policy, in which individual users cannot consume a disproportionate amount of the limited quota provided by Google for OGCS.

Given Push Sync triggers an automatic sync within 2 minutes of any calendar change within Outlook, an additional scheduled sync should only be required one or twice a day, if at all.


### Why is Outlook freezing/becoming unresponsive when OGCS syncs?
If you are syncing an Exchange account, the first thing to check is that [Outlook is configured to run in cached mode](https://support.microsoft.com/en-us/office/turn-on-cached-exchange-mode-7885af08-9a60-4ec3-850a-e221c1ed0c1c) - this is the Microsoft recommendation and default option.  

Otherwise, check the date range OGCS is configured to sync - if it contains 100s or 1000s of calendar items, see if reducing the date range helps at all. Remember, if you have very long-running recurring series with lots of exceptions (think a daily meeting that's been running for years and has numerous cancellations or alterations in the time), these are very intensive to process and sync, so it's best practice to avoid such recurring series if at all possible.  

#### Repairing a corrupted Outlook data file
Sometimes, there may be a particular calendar item that is problematic, or your Outlook `.pst` or `.ost` files might have grown too large. An `.ost` file can be [deleted safely](https://learn.microsoft.com/en-us/outlook/troubleshoot/data-files/errors-have-been-detected-in-.ost-file), as it is just an offline cache of your online account and it will automatically rebuild. For a `.pst`, the [Microsoft Inbox Repair tool](https://learn.microsoft.com/en-us/outlook/troubleshoot/data-files/how-to-repair-personal-folder-file) can be run.  

#### Examine the OGCS log file
Lastly, you could try increasing the logging level to `FINE` in OGCS settings and running a sync. By examining the log file entries and their timestamps, it may be possible to identify the calendar item that causes a significant delay; manual deletion of this item is very likely to resolve the issue.


### What does the "Merge with existing entries" option do?
This will preserve calendar events that were not created by this tool, or are not related to the content you are syncing, you can select this option to stop the tool deleting them.  

However, it's recommended to sync to a dedicated calendar (contains no other items) if at all possible.


### Why am I getting duplicates created?
The simplest answer my be that `Disable deletions` is checked, and the duplicates would have otherwise been deleted. Uncheck `Disable deletions` and optionally check `Confirm deletions` to manually confirm each deletion.

Note, if you have `Merge with existing entries` checked, then only items that you have deleted in the source calendar (e.g. Outlook) will be deleted in the target calendar (e.g. Google).

#### Duplicates due to colour/category exclusion

Excluding calendar items through Google colour or Outlook category filters can cause unexpected sync behaviour, especially for bi-directional sync where the consequences may not be obvious.

Firstly, if any items have been deleted that should not have been, recover them from the [Google "Bin"](https://calendar.google.com/calendar/u/0/r/trash) or [Outlook "Deleted Items"](https://support.microsoft.com/en-gb/office/recover-and-restore-deleted-items-in-outlook-49e81f3c-c8f4-4426-a0b9-c0fd751d48ce#picktab=classic_outlook) folder as required.

To automatically remove duplicate items, the following example is for Outlook being the source "master" calendar and Google having the duplicates due to colour exclusion:-

1. Turn off scheduled syncs, to avoid one firing in the middle of re-configuring settings.
    1. Go to `Settings` > `How` > `Sync Interval` and set to `0`
1. Set the direction of sync to one-way, selecting the source calendar as the one without duplicates - ie Outlook -> Google.
    1. If both calendars have duplicates, manually delete them from the source calendar
1. Bring the Google items back in scope by removing the colour exclusion the duplicates have (e.g. default calendar colour)
1. Ensure `Disable deletion` is unchecked and, optionally, uncheck `Confirm deletions`
1. Run a sync and see the duplicate Google items get removed

💡 When reinstating two-way sync and excluding colours or categories, it is very likely the correct configuration is to **not** check "Delete synced items if excluded".



### Why am I getting undeliverable notifications from Google for recipients \*\*\*@\*\*\*.ogcs?
See [Why are my meeting attendees getting notified of updates to Events in Google?!](#why-are-my-meeting-attendees-getting-notified-of-updates-to-events-in-google)

There may situations where you _do_ actually want invites to be sent by Google, for example if Google is your primary calendar and you also want two-way synchronisation of attendees. In this case, turn off email address cloaking and perform a full sync (by holding the `Shift` key and clicking the `Sync` button) in order to update any already cloaked Google attendees.


### Why are my meeting attendees getting notified of updates to Events in Google?!
Unfortunately, this is nothing OGCS is doing, but several reports of it have been made. It would appear from several similar postings on Google's forums ([here](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&uact=8&ved=0ahUKEwihqoj_-LbKAhUF7HIKHV35CxoQFggzMAI&url=https%3A%2F%2Fproductforums.google.com%2Fforum%2F%23!msg%2Fcalendar%2F6ACPsXS-THY%2FgWIMNbSfWrAJ&usg=AFQjCNFMiyAjsabDJnRw9goP7Hvv6An2xg&sig2=quHjK_CYSAuEV-rdd-cxFw) and [here](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwihqoj_-LbKAhUF7HIKHV35CxoQFgggMAA&url=http%3A%2F%2Fproductforums.google.com%2Fd%2Ftopic%2Fcalendar%2F6ACPsXS-THY&usg=AFQjCNGK2O1Bm8KrgQStnKPxmx8lQSAduQ&sig2=YzdE8mE8X0Njhopx8rq2Rg)), that this was an issue that plagued it's own original calendar sync tool...but was never resolved.

In response to this, v2.6.2 introduced a new setting "Cloak email in Google" that is turned on by default and will append `.ogcs` to the email address of the meeting attendees. By "cloaking" the real email address in this way, if Google _does_ attempt to send out unsolicited email, it will be undeliverable. The side effect of this is you may notice undeliverable notifications in your Gmail (evidence the cloaking has prevented the email reaching the meeting attendees).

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

If OGCS won't start, or to go to the settings folder directly, open Windows Explorer:-
* for installed OGCS, enter `%APPDATA%\Outlook Google Calendar Sync` directly into Windows Explorer address bar
* for portable OGCS, navigate to the folder you deployed the software to

### Why Does OGCS Need to Run on a PC?

Granted, it would be nice for OGCS not to need installing on a PC that is powered on for it to sync. Everyone wants cloud solutions that "just work" 24/7, so what's the deal with OGCS?

* From its origin, OGCS has been focused on users who are sat behind a corporate firewall connecting to Exchange accounts and want to sync out to Google. A cloud service outside of their company's walled garden (IT services and infrastructure they directly manage) would be very unlikely to be able to successfully connect to the Exchange account...unless of course their company's IT isn't especially worried about security and random third party services connecting in from the internet!
    * For this use case, running OGCS on a work computer that is powered on whilst the user is working isn't an issue
* Developing a cloud solution would either 
    * require considerable technical knowledge from the user to setup up; or
    * be a cost for me to host the service - and there are plenty of other players in the market already offering that
* Time. There isn't enough available for me to maintain both OGCS as it is now, plus a cloud hosted equivalent :slightly_frowning_face: 