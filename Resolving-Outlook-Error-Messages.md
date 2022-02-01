- [One or more items in the folder you synchronized do not match](#one-or-more-items-in-the-folder-you-synchronized-do-not-match)
- [How do I resolve the error "too many Outlook items open"?](#how-do-i-resolve-the-error-too-many-outlook-items-open)

### One or more items in the folder you synchronized do not match
> One or more items in the folder you synchronized do not match. To resolve the conflicts, open the items, and then try this operation again.

This error occurs when the local Outlook `.ost` off-line cache file is out of sync with the externally manage Exchange Server content. There are several potential ways of resolving this.

#### Reboot Windows
Yes, this really has been reported by a user as a fix! 🙄 

#### Delete the Offline Calendar Items
1. In Outlook, right-click on the calendar folder you are syncing with OGCS and select `Properties`
2. On the `General` tab, click `Clear Offline Items`.
3. Perform a `Send and Receive` to resync your calendar, before syncing with OGCS again.

#### Manually Identify Conflicts

1. Open the folder list view in Outlook by clicking on Folders on the navigation section located in the lower left portion of the Outlook main window.
2. Select the specific mailbox that is having this issue, highlight one of the folders (Calendar, Contacts, Tasks, or Notes) where you suspect the problem exists, and change its view to list. To do this click on View  and elect List.
3. Sort the records by icon. To do this, click the folded page icon in the title bar above the category heading.
4. Scroll down until you find one or more items with a crossed swords icon.
5. Double-click on the item with crossed-swords icon and from the "Conflict Resolution" window select to keep the item with the most recent date.
6. Once all conflicts are "resolved" the issue should be resolved.

#### Delete the Offline Storage File

Locate your Outlook `.ost` file for the Outlook mail profile that is experiencing this issue and rename or delete this file. You must close Outlook before doing this to avoid the file being locked by Outlook. When you restart Outlook perform a send/receive and Outlook will start to reconstruct the Outlook off-line `.ost` file.

#### Re-add the Mail Account and/or Profile

Another way of deleting the `.ost` file is to either [remove the mail account](https://support.microsoft.com/en-us/office/remove-or-delete-an-email-account-from-outlook-1fa900ae-6dc8-468c-b754-10292f7ee47a) or [remove the entire mail profile](https://support.microsoft.com/en-us/office/remove-a-profile-d5f0f365-c10d-4a97-aa74-3b38e40e7cdd). Once done, add the account/profile back and the issue should be resolved.


### How do I resolve the error "too many Outlook items open"?
> The number of items that can be opened at one time has been limited by the server administrator. First, close any open messages, or remove attachments and pictures from unsent messages you are composing.

This may affect those syncing with Outlook Exchange accounts, which have not been configured for a cached connection. The first thing to try is [enabling a cached connection](https://support.microsoft.com/en-us/office/turn-on-cached-exchange-mode-7885af08-9a60-4ec3-850a-e221c1ed0c1c).

Other workarounds within OGCS configuration may be:
* Reducing the date range you are syncing
* Removing any Outlook category in/exclusion criteria 
