# Elf Watch

A browser-based classroom noise meter. Put it up on the whiteboard and the longer the class stays within the target noise level, the more cheeky elves pop out of the nooks and crannies of the classroom to play.

- Up to 100 unique elves, each with their own name and look (size, colour, hair and more)
- Every new elf is added to the Elf Ledger, a collection of trading cards with stats and special moves (click a card to enlarge it)
- Rarer elves turn up the longer the class stays in range: shiny special elves after 5 in a row, and Santa's own elves after 10
- Elves scurry away with a little sound effect when the class gets too loud, and the Ledger has its own sounds: opening, closing, card shuffles, icy sparkles for special cards and jingle bells for Santa's

## Using it

Go to **https://mrdp.co.uk/elf-watch/**, or open `index.html` from this repository in a browser (Chrome or Edge work well), press **Start listening** in the top left and allow microphone access when asked. **Elf Ledger** is in the top right, and Calibration (settings) is the **cog** in the bottom right; every visit opens with a quick sound check (a live test meter, the noise limit, microphone sensitivity and the quiet time for each new elf), so you can recalibrate for a different room or class. The very first visit in a fresh browser opens with a Welcome to Elf Watch pop-up framed in fairy lights, alone on a grey snowy sky where bigger elves peek in head first from the edges every 3 to 10 seconds with a puff of icy snow and sleigh bells, briefly explaining the activity, the sound check, the time between elves (younger classes may like a shorter gap) and the Elf Ledger. Its button leads to the setup (on the same snowy sky, where the snow slowly settles into a drift along the bottom, with the elves always peeking in clear of the pop-up), which adds choosing (or restoring from) a backup folder or file to the sound check. It runs entirely in the browser; no audio is recorded or sent anywhere. When online, the windows show the local weather from [Open-Meteo](https://open-meteo.com) using your location, or a city set in Calibration › Classroom. Offline, it snows.

## Fitting the hiding spots

Open **Calibration › Elves** and press **Edit hiding spots**. Drag a spot's red dot to move it. For a closer fit, click inside the selected spot's box or on its blue outline to add a point, then drag the white points around corners. The elf can only be seen inside the blue shape. Double-click a point to remove it, or press **Reset shape** to go back to a straight edge.

## Backing up your elves

The collection is saved in the browser, so clearing the browser's cache would lose it. Open **Calibration › Backup** and press **Choose backup folder** (Chrome or Edge) to keep a copy that updates automatically after every new elf. If the elves ever disappear, choose the same folder again to bring them back. In other browsers, use **Download a backup file** and **Load a backup file**.

## Website

The app is published with GitHub Pages at **https://mrdp.co.uk/elf-watch/**. The domain itself belongs to the website repository [dazzyp83.github.io](https://github.com/dazzyp83/dazzyp83.github.io), which holds the mrdp.co.uk homepage; GitHub serves this repository under it at `/elf-watch/` automatically, so this repository needs no `CNAME` file. The website needs HTTPS, because browsers only allow the microphone on secure pages.

## Versions

- **1.0** (December 2026): first full release.
