| [FAQs](FAQs) > Outlook Security |
|:--- 

> [!TIP] 
> :star2: If you have OGCS set to start on system startup, and have already followed the configuration advice below, try adding a delay (eg. 300 seconds) - it seems it can take a while for Outlook to work out if it has the latest virus definitions or not.
> 
> :star2: Syncing attendees may make these pop-ups occur more often. If you don't need them synced, uncheck the `Attendees` box under `Sync Options` on the `Settings` tab.  

## Why am I getting Outlook security pop-ups?
<img src="https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/images/wiki/oom_security_popup.png" align="right" alt="A program is trying to access email address information stored in Outlook. If this is unexpected, click Deny and verify your antivirus software is up-to-date. For more information about email safety and how you might be able to avoid getting this warning, click Help. Allow access for 1 minute."/>
This is a built-in Microsoft feature for Outlook to try and prevent against malware programmatically accessing your Outlook application, address book or contacts.
<br/><br/>  

When OGCS is interrupted due to this popup, you may also see a notification that says "Your Outlook security settings may not be optimal". When clicked, this wiki page should be displayed (except for [bug #1870](https://github.com/phw198/OutlookGoogleCalendarSync/issues/1870#issuecomment-2153207698)).

### How can I stop it happening?

#### Outlook 2007 and newer
These versions provide more flexibility, with several settings to be chosen from under `Outlook Options > Trust Center Settings > Programmatic Access`:-

* `Warn...when antivirus is out of date` - preferable
    * Obviously your AV definitions _do_ actually need to be up to date to prevent pop-ups
* `Never warn`

![Outlook Security Trust Center](https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/images/wiki/outlook_trust_center.png)

If these options are disabled, then you may need to [start Outlook with administrative privileges](http://www.slipstick.com/developer/change-programmatic-access-options).

#### Outlook for Office 365

_Tested: 32-bit Click-To-Run Office running on 64-bit Windows 10_

If the above settings still don't prevent the pop-up, directly setting registry keys may also provide a solution. The below was obtained from [here](https://www.sagecity.com/ca/sage_50_accounting_ca/f/sage-50-ca-printing-emailing-and-importing/123303/what-are-current-regedit-or-gpedit-fixes-to-bypass-mapi-popups-click-to-run-office-365) and solution confirmed on [issue 1264](https://github.com/phw198/OutlookGoogleCalendarSync/issues/1264).

Microsoft [KnowledgeBase article 3189806](https://docs.microsoft.com/en-US/outlook/troubleshoot/security/a-program-is-trying-to-send-an-email-message-on-your-behalf) explains the ObjectModelGuard and covers and how to tell if your Office install is an `MSI` or `Click-to-Run` - up to and including Outlook 2019.

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\WindowsMessagingSubsystem]
"MAPI"="1"

[HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\Security]
"AdminSecurityMode"=dword:00000003
"PromptSimpleMAPISend"=dword:00000002

[HKEY_CURRENT_USER\Software\Policies\Microsoft\Office\16.0\Outlook\Security]
"AdminSecurityMode"=dword:00000003
"PromptOOMSend"=dword:00000002
"promptoomaddressinformationaccess"=dword:00000002
"promptoomaddressbookaccess"=dword:00000002
"PromptSimpleMAPISend"=dword:00000002
"PromptSimpleMAPINameResolve"=dword:00000002
"PromptSimpleMAPIOpenMessage"=dword:00000002

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office\16.0\Outlook\Security]
"ObjectModelGuard"=dword:00000002

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office\ClickToRun\REGISTRY\MACHINE\Software\Wow6432Node\Microsoft\Office\16.0\Outlook\Security]
"ObjectModelGuard"=dword:00000002

[HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Microsoft\Office\16.0\Outlook\Security]
"ObjectModelGuard"=dword:00000002
```

#### Outlook 2003
Your options on this version are limited. However, there are some third party tools you can install which may help:-

* [Advanced Security for Outlook](https://www.mapilab.com/outlook/security/) - tested on 2003 and works very well **<Recommended>**
* [ClickYes](http://www.contextmagic.com/express-clickyes) - untested
