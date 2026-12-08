# SOTREP Live

![Downloads](https://img.shields.io/github/downloads/MrNickIE/sotrep-live/total?label=installs%20%2B%20updates) ![Latest release](https://img.shields.io/github/v/release/MrNickIE/sotrep-live?label=latest)

## Install from this link, nothing else

**https://github.com/MrNickIE/sotrep-live/releases/latest/download/sotrep-live.user.js**

Open it in Chrome with [Tampermonkey](https://www.tampermonkey.net/) installed and click **Install**. It then updates itself whenever a new version is pushed here.

**Do not download the file and paste it into Tampermonkey.** You end up on a frozen copy with no updates. If you already did, delete that copy and use the link.

A Tampermonkey userscript that shows the Sea of Thieves players you meet, live, with their [SoT Rep](https://www.sotrep.com) reputation.

It turns `https://www.seaofthieves.com/friends` into a second-screen board. While you play, any new name that lands in Rare's "Recently Met" list appears at the top, colour-coded by SOTREP reputation, with a link to the player's profile.

Independent personal tool. Not affiliated with, or endorsed by, SoT Rep, Rare or Microsoft. It uses no special access: everything it does, you could do by hand in two browser tabs.

![The Recent board: players you just met, colour-coded by reputation, with a live streamer and their Xbox status](images/board.png)

<sub>Screenshots use made-up players with names blurred.</sub>

## How it works

- It reads the same `Recently Met` data the seaofthieves.com friends page shows, using your normal seaofthieves.com login: every 20 seconds while you are meeting people, once a minute after ten quiet minutes, every three minutes when the tab is hidden and nothing has changed for half an hour, each with a few random seconds added. It backs off for several minutes if the site asks it to or does not answer.
- Any gamertag it has not seen before is a new encounter. It is looked up on sotrep.com the same way the site's own search box does, using your sotrep.com login, and shown on the board.
- Lookups run one at a time, 3 s apart, and are cached for 24 hours. A new player on your Recent board normally costs two requests: the lookup, then their hours played (sotrep.com keeps those apart), still 3 s apart in the same queue. Hours wait until every waiting lookup is done, so they never delay an alert. There is deliberately no bulk lookup. If sotrep.com rate-limits you anyway, the board pauses lookups for the time it asks and carries on afterwards; the status line says so.
- The first run takes the current list (around 180 names) as a baseline and does not look any of them up, so the board only shows genuinely new encounters.
- Opening the board after a break (more than 10 minutes, or on a different PC from the one you play on) works the same way: names that joined Rare's list while it was closed are not looked up and do not go on Recent. They wait in their own group at the bottom of History, each with a Look up button. A single read with more than 30 new names is treated the same way.
- Nothing touches the game client. The two calls are the same ones the two websites make themselves.

## Setup, step by step

1. Install [Tampermonkey](https://www.tampermonkey.net/) in Chrome.
2. In `chrome://extensions`, open Tampermonkey's details and turn on **Allow User Scripts** (older Chrome: the **Developer mode** toggle). Without this userscripts never run.
3. Open the install link at the top of this page and click **Install**.
4. Make sure you are signed in to both seaofthieves.com and sotrep.com in that browser.
5. Open `https://www.seaofthieves.com/friends`. Allow the one-time requests to connect to sotrep.com (and twitch.tv, discord.com if you use those alerts).

Updates arrive on their own, usually within a day. Tampermonkey menu, **Check for userscript updates**, pulls one immediately.

### Firefox and other browsers

Works the same in Firefox with the [Tampermonkey add-on](https://addons.mozilla.org/firefox/addon/tampermonkey/): install the add-on, open the install link at the top, click Install. Skip step 2 above; that toggle is a Chrome thing. Edge and Brave behave like Chrome, including step 2. Violentmonkey should also work but is untested; Greasemonkey will not, as it lacks the `GM_` functions this script uses.

Whatever the browser, allow the one-time requests Tampermonkey shows for sotrep.com (and twitch.tv, discord.com if you use those alerts). If a lookup sits on "queued…" for ages, that prompt is waiting for you: click the Tampermonkey toolbar icon while on the friends tab and choose **Always allow domain**. After 30 seconds the row says so and offers Retry.

## Using it

- **Recent** shows your current session (it survives a refresh). A session follows your own Xbox status: it starts when the board sees you start playing Sea of Thieves and ends once Xbox has said for 15 minutes that you are not playing, so a late reading or a quick crash and relaunch never cuts it short, two sittings in one evening stay apart and a long quiet spell does not split one. If Xbox hides your status, a session is a run of meetings with no gap over 90 minutes. **Red players are pinned** at the top under Watch out for the whole session (Settings, Display turns this off). A **session card** at the top sums it up, "Playing since 19:02" while you play: how many players, a bar showing how many were red, orange, yellow and clean, how many you had met before and how many are streamers, plus who to **watch out** for and who is **live on Twitch** right now. A row that says **met 3 times, before that yesterday** is someone you have met again; hover it for every date. Cards on Recent, including names you type in, also show **hours played** in Sea of Thieves when Xbox shares it.
- **History** is a table of everyone met in the last 30 days, newest first and grouped by day: reputation, how many times you met them, tags and socials, and when. Anyone not yet checked has a **Look up** button. Older encounters and names from the baseline sit in collapsed groups at the bottom. History has a **search box** (name, social handle or tag) and filters for colour (each showing how many players it holds), streamers, and players met more than once. After 30 days a player's stored rep is cut down to their colour and summary, which keeps the script light; meet them again and they are looked up afresh.
- **Check a gamertag** looks up any name you type, for players you spot in game before Rare registers them. A Twitch channel name works too: if no pirate has that gamertag, sotrep is asked for the pirate linked to that Twitch account.
- **React** on a Recent card opens the same reactions a sotrep.com profile has (Suspicious, Skilled, Clown, Friendly) with their counts. One click adds yours, a second click takes it back. It uses your sotrep.com login, only appears for players the game put on your board (not names you typed), and sends nothing until you press it. If sotrep.com asks for a captcha, the status line offers **Open sotrep.com**; do it there and come back.
- Alerts fire only for players the game registered on its own. Manual lookups (the Check box, History's Look up buttons) never alert.
- **Settings** (the gear button, top right) opens the alert settings, the display choices, backup, diagnostics and an About section with a link back to this page (the SOTREP Live logo links here too). Switch on what you want to be told about: red (severe flags or banned accounts), orange (moderate flags), purple (a linked streamer who is live), in any mix. A chime plays in the tab by default. Paste a Discord webhook URL to have flagged players posted to a private channel with the rep summary and a profile link, which is the reliable route while a game has the screen. A Windows desktop notification is also available but is hidden behind a full-screen game. **Test alerts** fires every enabled channel once.
- **Streamers**: a player whose sotrep profile links a Twitch channel is checked against Twitch when they appear, once more a minute later if that first check says not live (Twitch can lag a stream that has just started), then every five minutes while on the Recent board. If they are live, the row gets a purple **LIVE on Twitch** pill that opens the stream, and the streamer alert fires (chime, Discord embed with the stream link). Offline streamers just show their Twitch link. The panel has a box to test the live check against any channel name.
- **Clear board** empties the Recent board, and it stays empty after a refresh. **Reset everything** (press twice) forgets everyone and re-baselines. Both live in Settings, under Your data, so they cannot be hit by accident.

Each player has a reputation badge with its own shape as well as its colour: green tick clean, yellow circle light flags, orange triangle moderate, red octagon severe or banned accounts. The ring round their picture matches.

![History: everyone you have met, grouped by day](images/history.png)

![Settings: alerts by chime, Discord or desktop notification, theme, layout and backup](images/settings.png)

![Light theme and compact layout, History filtered to players met more than once](images/light.png)

## Your data and backups

Everything the tool remembers (who you met, lookups, settings) is stored by Tampermonkey in the browser you use it in. Nothing is sent anywhere, and nothing is shared between browsers or computers. A new browser, a different PC or a Tampermonkey reset starts empty.

**Settings, Backup** fixes that. **Export backup** saves everything to a file. **Import backup** adds a backup back in: new players are added, and where both have the same player the newer entry wins. Your Discord webhook is a posting credential, so it is never written to the file and an import never changes it. The meeting log behind "met 3 times" and the session card keeps 30 days.

## Display

**Settings, Display** has a dark theme (the default), a light theme, or match your device, and a compact layout that fits more players on screen. After an update a short **What's new** note appears once.

## Limits

- Rare's list has no timestamps and no direct "met again" signal. It is newest first, but meeting someone again does not move them: they keep the place their first meeting gave them. So the board infers it: the list is capped and rolling, so a name that has dropped off and comes back is treated as meeting them again (back to the top of Recent, alerts apply). Anyone still in the list when you meet them again, however long ago you first met, will not re-trigger. Until your list fills up and names start dropping off, that is everyone you have met before. Players from before tracking started show as new only once they have dropped off and returned.
- "Online" and "Playing SoT" come from Rare, which gets them from Xbox Live presence, so they only appear when the other player's privacy settings allow it. When Xbox shares nothing the row shows just the time you met them; it never claims someone is offline, since they were on your server when they appeared.
- "Met 3 times" counts from version 1.0.3 onwards. A player you had met before then starts from the one time the tool remembered.
- Pictures come from Rare's list; manual lookups get a lettered placeholder unless sotrep.com holds an image.

## For developers

`tools/screenshots.js` makes the pictures above and `tools/test.js` checks the board, History filters, themes, backup and what's new in a real browser. Both load the real script against made-up players and answer every request locally (`tools/demo.js`). From the repo root, with Playwright installed: `NODE_PATH=$(npm root -g) node tools/test.js`.
