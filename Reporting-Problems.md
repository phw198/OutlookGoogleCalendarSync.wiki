# Found a Bug?

A lot of work has gone into this project, aiming to cater for many different versions of Outlook and types of usage. If you discover a bug, please help squash it! :beetle: 

1. Make sure you are using the [latest](../releases) ![latest release](https://img.shields.io/github/release/phw198/OutlookGoogleCalendarSync/all.svg) (alpha if available) via one of the two options below:
   * Upgrade through OGCS:
       * Go to the `About` tab and tick the `Check for Alpha releases` box
       * Click `Check For Update`
   * [Download the latest version directly from the project website](https://phw198.github.io/OutlookGoogleCalendarSync/)
   * Download the `OGCS_Setup.exe` _Assets_ file from the [GitHub releases](../releases) page
1. [Search existing Issues](../issues) - see if it's already been reported.
   * There may already be a hotfix available.
   * You may be able to add value information to help fix it!
   * Subscribe to the Issue to receive update notifications.
1. Reckon it's a brand new Issue? Read on to log it!

:no_entry_sign: Do not post issues about Outlook security pop-ups unless you have [read and understood why it's happening](FAQs#what-is-this-security-pop-up-i-keep-getting) and have something further to add.

## Submitting an Issue
Create a [new Bug Report](../issues/new/choose) Issue. Describe the problem, including:
1. Version of OGCS
1. What you did to produce the problem
1. Does it repeatedly happen/is it a reproducible issue 
1. **Include your log file** (see below)

:warning: Don't upload the `settings.xml` file unless requested, and definitely **don't** upload `Google.Apis.Auth.OAuth2.Responses.TokenResponse-user` - this is your private key to update your Google account.
    
## Locating Your OGcalsync.log File
If OGCS can be opened, go to `Settings > Application Behaviour > Logging > Open Log`.  

Otherwise open Windows Explorer and in the address bar enter `%APPDATA%\Outlook Google Calendar Sync`.  
![](https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/images/wiki/win_explorer_log.png)  
:spiral_notepad: If you're running in *portable* mode, then navigate to wherever you are running OGCS from.

>Note: The `OGcalsync.log` file will have details of your calendar items and other attributes, depending on the logging level set.  
>There is an option to "Anonymise calendar subjects" in logs going forward, but please only turn this on if you feel it really necessary as it makes reading the log files a lot more arduous.

## Posting Your OGcalsync.log File
### Create a Gist :+1:
These can be public (your files can be seen against your profile) or private (only those with the link can see it).
* Create a [new gist](https://gist.github.com/), paste in your `OGcalsync.log` contents and save it.
   * If it's *public*, copy the URL to the comment of the Issue it's related to.
   * If it's *private*, [email me](mailto:ogcs@paulwoolcock.co.uk) with the URL, or [view my GitHub profile page](https://github.com/phw198) for other ways of contacting.

### Attach File
Attach the file directly to the Issue.  
If you also want to upload older log files, for example if you have logging set at `FINE` and it is producing a lot of output, then this will require you to either:
* change the end of the filename(s) to `.log` - i.e from `OGcalsync.log.2019-04-15` to `OGcalsync.log.2019-05-15.log`; or
* to zip up all the logfiles (eg `issue-123-logs.zip`) and upload

### Upload to Developer's Google Drive
Upload to my Google Drive via [this Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfj5RICB-L6jNyZ0EpvkRthN8n8VIlSMQqftS7lnIGmztBxnA/viewform) 

### Use Your Own DropBox/Google Drive
Pick your tool of choice and [email me](mailto:ogcs@paulwoolcock.co.uk) with a link to the file, or [view my GitHub profile page](https://github.com/phw198) for other ways of contacting.

# Applying a Hotfix
If the issue requires a fix, a zipped hotfix executable will be posted to the Issue page. Note that hotfixes posted across different issues are not cumulative unless specifically stated - i.e hotfix 2.7.8.5 on issue 321 does not include hotfix 2.7.8.3 from issue 123.

To test a hotfix:

## Check You are on the Latest Alpha Release
* Run the OGCS application and go to the "About" tab
* Make sure the first three sets of numbers matches that of the hotfix. For example, if hotfix `2.7.8.3` has been release, you need to be running `2.7.8.0`. If you are on a previous version, eg `2.7.4.0`, you must upgrade before applying the hotfix.

## Find the Location Where the Application Executable is Running From
* On the "About" tab double-click the "Running From" value to open the path in Windows Explorer
   * The directory will be something like: `C:\Users\<userid>\AppData\Local\OutlookGoogleCalendarSync\app-<release>`  

> [!IMPORTANT]
> The below instructions must be carried out in this `app-<release>` directory, eg `app-2.7.8-alpha` and  
> **not** the parent directory `C:\Users\<userid>\AppData\Local\OutlookGoogleCalendarSync\`

* Exit the OGCS application
* Copy or rename your existing `OutlookGoogleCalendarSync.exe` file
* Download the hotfix zip file and extract its file(s) to your application directory, eg `app-2.7.8-alpha`
* Run the OGCS application
   * You may need to [unblock the hotfix executable](https://github.com/phw198/OutlookGoogleCalendarSync/wiki/Known-Issues#windows-defender-smartscreen-protected-your-pc) if Windows Defender or some anti-virus has a problem with it.
* Confirm in the "About" tab the version shows the hotfix number eg. `2.7.8.3`