# Limitations

## Moving Calendar Items Through Sync Window Bounds
Depending whether an item is moved into or out of the synced date range, it may cause a duplicate to be created in the target calendar, or the original to be deleted.

### Outlook Appointments
From v2.8.4, OGCS should be able to detect this situation occuring and automatically advise and alter the sync window date-range accordingly, thus preventing incorrect creations/deletions.

### Google Events
Unfortunately, there is no way to detect moved items in Google.

## 2-Way Sync

### Outlook Appointment Copy & Paste
When two-way sync is configured and an already synced Outlook appointment is copied (either by `Ctrl+C`&`Ctrl+V` or `Ctrl`+`Click and drag`), **OGCS must be running in the background**. If it is not, deletions of the both the original and copied calendar entries will propagate across both Google and Outlook.

To mitigate this, and for users for whom it may not be possible to have OGCS always running in the background, [VBA code has also been provided](https://github.com/phw198/OutlookGoogleCalendarSync/tree/outlook-vba) that runs natively inside Outlook. 

### 