WebNotes – course-wise learning notes (HTML/CSS/JS, no server)

RUN ON PC
  Double-click index.html (works in Chrome/Edge). For "Install app" + offline,
  serve it over https or http://localhost (e.g. `npx serve .` in this folder).

PUT IT ON YOUR PHONE (free, ~3 minutes)
  1. Create a GitHub repo, upload all files in this folder, then
     Settings > Pages > Deploy from branch (main / root).
     (Or drag this folder onto https://app.netlify.com/drop)
  2. Open the https://... address on your phone.
     Android Chrome: menu > Install app.   iPhone Safari: Share > Add to Home Screen.
  3. In the app on PC: Settings > "Hosted app address" = that https URL.
     Backup > Send to phone > Create link > send it to yourself > open on phone.
     Notes import automatically.

FILES
  index.html              the whole app
  manifest.webmanifest    install info (name, icons, colours)
  sw.js                   offline support
  icon*.png / icon.svg    app icons

Data lives in each browser's localStorage (~5 MB). Export a backup regularly.
