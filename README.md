# Elf Noiseometer

A browser-based classroom noise meter. Put it up on the whiteboard and the longer the class stays within the target noise level, the more cheeky elves pop out of the nooks and crannies of the classroom to play.

- Up to 100 unique elves, each with their own name and look (size, colour, hair and more)
- Every new elf is added to the Elf register, a collection of trading cards with stats and special moves (click a card to enlarge it)
- Rarer elves turn up the longer the class stays in range: shiny special elves after 5 in a row, and Santa's own elves after 10
- Elves scurry away with a little sound effect when the class gets too loud, and the register has its own sounds: opening, closing, card shuffles, icy sparkles for special cards and jingle bells for Santa's

## Using it

Open `index.html` in a browser (Chrome or Edge work well), press **Start listening** in the top left and allow microphone access when asked. **Elf register** is in the top right, and Calibration (settings) is the **cog** in the bottom right; on first visit a welcome popup points to it for setup and choosing a backup folder, and the elf story, Practice mode and Full screen are at the bottom of the Calibration panel. It runs entirely in the browser; no audio is recorded or sent anywhere. When online, the windows show the local weather from [Open-Meteo](https://open-meteo.com) using your location, or a town set in Calibration › Classroom. Offline, it snows.

## Fitting the hiding spots

Open **Calibration › Elves** and press **Edit hiding spots**. Drag a spot's red dot to move it. For a closer fit, click inside the selected spot's box or on its blue outline to add a point, then drag the white points around corners. The elf can only be seen inside the blue shape. Double-click a point to remove it, or press **Reset shape** to go back to a straight edge.

## Backing up your elves

The collection is saved in the browser, so clearing the browser's cache would lose it. Open **Calibration › Backup** and press **Choose backup folder** (Chrome or Edge) to keep a copy that updates automatically after every new elf. If the elves ever disappear, choose the same folder again to bring them back. In other browsers, use **Download a backup file** and **Load a backup file**.
