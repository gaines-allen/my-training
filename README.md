# My Training

A workout tracker that runs entirely in the browser. Paste a plan from a chat, check
off sets at the gym, log what you lifted, and see last session's numbers next time.

## Getting it on your phone

Open the site in Safari, tap the share button, then "Add to Home Screen". It opens
fullscreen with no browser bars and works with no signal.

## How it is built

One file, `index.html`, holding the markup, styles, and logic. No framework, no build
step, no server. Editing that file and pushing to `main` is the entire deploy process.

Supporting files: `sw.js` caches the app for offline use, `manifest.webmanifest` makes
it installable, and the icons are the home-screen artwork.

## Where the data lives

In this browser's local storage on this device, and nowhere else. Nothing is uploaded,
there is no account, and no other device can see it. That also means clearing your
browser data wipes it, so use the Download backup button in settings before you clear
site data or switch phones. Restore from backup reads that file back in.

## Local preview

Any static file server works, for example:

    npx serve .
