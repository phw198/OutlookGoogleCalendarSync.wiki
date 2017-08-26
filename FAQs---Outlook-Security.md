| [FAQs](FAQs) > Outlook Security |
|:--- 

:star2: From v2.6.1, if you are still seeing these pop-ups, it will be because you are syncing meeting attendees. If you still wish to sync attendees keep reading, otherwise uncheck the `Attendees` box under `Sync Options` on the `Settings` tab.

## Why am I getting Outlook security pop-ups?
<img src="https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/images/wiki/oom_security_popup.png" align="right"/>
This is a built-in Microsoft feature for Outlook to try and prevent against malware programmatically accessing your Outlook application, address book or contacts.

### How can I stop it happening?
#### Outlook 2003
Your options on this version are limited. However, there are some third party tools you can install which may help:-

* [Advanced Security for Outlook](https://www.mapilab.com/outlook/security/) - tested on 2003 and works very well **<Recommended>**
* [ClickYes](http://www.contextmagic.com/express-clickyes) - untested

#### Outlook 2007 and newer
These versions provide more flexibility, with several settings to be chosen from under `Outlook Options > Trust Center Settings > Programmatic Access`:-

* `Warn...when antivirus is out of date` - preferable
    * Obviously your AV definitions _do_ actually need to be up to date to prevent pop-ups
* `Never warn`

![Outlook Security Trust Center](https://github.com/phw198/OutlookGoogleCalendarSync/raw/master/docs/images/wiki/outlook_trust_center.png)

If these options are disabled, then you may need to [start Outlook with administrative privileges](http://www.slipstick.com/developer/change-programmatic-access-options).