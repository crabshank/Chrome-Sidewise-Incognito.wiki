Fixes the error that broke compatibility because of the addition of pendingUrl to Chrome, works with incognito tabs (should you enable it to), logs less, clears old backups tabs, and makes you confirm when you press the close button on an incognito row in the sidebar.

With tab(s) selected and the sidebar window in focus, pressing:

* Delete -> Closes tab(s)

* Shift + End -> Hibernates tab(s)

* End -> Discards tab(s)

The URLs of tabs closed in the sidebar are logged in the sidebar's console.

Put all these files into one folder, enable Developer Mode in Chrome, click 'Load Unpacked' and navigate to the folder, click on 'Details' then enable 'Allow in incognito'.