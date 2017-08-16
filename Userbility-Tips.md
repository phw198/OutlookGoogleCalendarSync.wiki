# Hint & Tips from the User Community

## Syncing Multiple Calendars
Although this is not yet available directly within OGCS, it is still [possible to set this up](https://github.com/phw198/OutlookGoogleCalendarSync/issues/165) by using portable versions of the app, one for each calendar to be synced.

## Delayed Startup of OGCS
⚡️ This feature is now built in to OGCS from v2.5.3, but for reference there is also the below manual workaround too.

If starting OGCS on startup of Windows causes problems with Outlooks own startup sequence, the following VBA script calls OGCS *after* Outlook has done its own startup things. 

Copy and paste the code into Outlook's `ThisOutlookSession` VBA module (hit `Alt`+`F11` to open the editor).

:round_pushpin: Remember to correct the paths to point to your OGCS installation folder.
```
' Startup: runs on Outlook start up
Private Declare Function ShellExecute Lib "Shell32.dll" Alias "ShellExecuteA" ( _
  ByVal hwnd As Long, _
  ByVal lpOperation As String, _
  ByVal lpFile As String, _
  ByVal lpParameters As String, _
  ByVal lpDirectory As String, _
  ByVal nShowCmd As Long _
) As Long

Private Sub Application_Startup()
' Start the Outlook to Google sync
  Dim RetVal As Long
  On Error Resume Next
  RetVal = ShellExecute(0, "open", "P:\Apps\OutlookGoogleCalendarSync\OutlookGoogleCalendarSync.exe", " ", "P:\Apps\OutlookGoogleCalendarSync", 3)
End Sub
