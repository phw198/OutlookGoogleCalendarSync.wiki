# Limitations

## Moving Calendar Items Through Sync Window Bounds
Depending whether an item is moved into or out of the synced date range, it may cause a duplicate to be created in the target calendar, or the original to be deleted.

### Outlook Appointments
From v2.8.4, OGCS should be able to detect this situation occuring and automatically advise and alter the sync window date-range accordingly, thus preventing incorrect creations/deletions.

### Google Events
Unfortunately, there is no way to detect moved items in Google.

## 2-Way Sync

### Outlook Appointment Copy & Paste
If the OGCS application is not running in the background when an already synced Outlook appointment is copy and pasted, this can cause unexpected deletions and/or duplications when the next OGCS sync runs. To mitigate this, it is possible to [manually deploy Outlook VBA code](https://github.com/phw198/OutlookGoogleCalendarSync/tree/outlook-vba) that can run and prevent this happening when OGCS is not running.

### 