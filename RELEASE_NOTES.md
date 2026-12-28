# Twitch Classic VOD Page v1.2.0

Brings back the old Twitch VOD page on your own videos.

Twitch is testing a new layout that fills your VOD pages with an Activity Spikes list and timeline. Only streamers and their editors see it. This extension switches it off, so you get the original page back.

## Features

- Restores the original VOD page layout
- On/off switch in the toolbar dropdown, which remembers your choice
- One-click refresh after you flip the switch on a Twitch tab
- Works in Chrome and Firefox

## Install on Chrome

Requires Chrome 111 or newer.

1. Download `twitch-classic-vod-chrome.zip` and unzip it somewhere permanent. Chrome runs the extension from that folder, so don't delete it.
2. Go to `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the unzipped folder.
4. Refresh any open Twitch tabs.

## Install on Firefox

Requires Firefox 128 or newer.

This build isn't signed by Mozilla, so Firefox removes it when you close the browser.

1. Download `twitch-classic-vod-firefox.zip`. There's no need to unzip it.
2. Go to `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and pick the zip.
4. Refresh any open Twitch tabs.

## Good to know

- While the extension is on, the Activity Spikes stats won't show on your VOD pages. Switch it off and refresh to get them back.
- It relies on Twitch still having the old page available. If Twitch removes it or changes how the test works, the new layout may come back until the extension is updated.

## Privacy

The extension only runs on `www.twitch.tv`. It doesn't collect or send any data. The only thing it saves is your on/off choice, in your browser.

---

Made by [Dash](https://twitch.tv/dashgmr). Not affiliated with or endorsed by Twitch.
