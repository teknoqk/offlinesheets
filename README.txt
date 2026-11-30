OFFLINE SHEETS: INSTALLABLE APP FOR iPHONE / iPAD (and everything else)

These 6 files are the whole app. Put them together on any HTTPS web host. They hold no
company data: workbooks are opened from each device and stay on that device.

1) PUT IT ONLINE (pick one, about 10 minutes, free)
   Netlify Drop:  go to app.netlify.com/drop, sign up, drag this whole folder onto the page.
                  You get a link like https://something.netlify.app. Rename it in Site settings.
   GitHub Pages:  new repository, upload these files, Settings > Pages > Deploy from branch (main).
   Cloudflare Pages works the same way.
   (SharePoint/OneDrive won't work: they download .html files instead of running them.)

2) INSTALL ON EACH iPHONE / iPAD (while online, once)
   Open the link in Safari > Share button > Add to Home Screen > Add.
   Open it from the new Home Screen icon and sign in. From then on it opens with no signal.
   Always use the Home Screen icon: data in the Safari tab is separate, and iOS can clear
   Safari's copy after 7 days of not using it. The Home Screen app keeps its data.

3) SAVING FILES ON iOS
   Export / Share my changes show a "File ready" box. Share > Save to Files (or OneDrive,
   Teams, Mail). To open a teammate's change file, tap Open a file and pick it from Files.

4) UPDATING
   Replace index.html with the new version, and change VERSION at the top of sw.js
   (e.g. v5.1 -> v5.2). Devices pick it up the next time they open the app with signal,
   then show "A new version is ready. Close and reopen the app".

Needs iOS / iPadOS 16.4 or later. Edits are stored per device until exported or shared,
so deleting the Home Screen app deletes unsaved edits.
