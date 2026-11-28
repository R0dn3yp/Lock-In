# LOCK IN — Mobile-ready PWA

## Run locally
Open `index.html` on a computer to preview the responsive website. Browser-based local storage saves data on that device.

## Install on your phone
To install as an app and enable offline support, the files must be hosted on an HTTPS website (or localhost). Opening the HTML file directly from a ZIP will display the site but will not enable PWA installation or service-worker offline caching.

1. Upload the contents of this folder to a static HTTPS host such as GitHub Pages or Netlify.
2. Open the hosted HTTPS address in Safari on iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch LOCK IN from the new home-screen icon.

On Android, open the HTTPS address in Chrome and use the browser menu → Install app / Add to Home screen.

## Data
Entries are saved in browser localStorage. They are not synced across devices. Clearing browser data may erase your entries, so keep the site data intact. A backup/export feature is a recommended next upgrade.
