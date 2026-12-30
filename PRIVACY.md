# Corvophase privacy policy

Version 3.1.1 · December 29, 2026

Corvophase processes audio and saves your settings in your browser. The extension sends no personal or playback data to its developer, advertisers, analytics providers or other third parties. It has no account, telemetry, tracking service or automatic error reporting.

## Where it runs

The extension runs on top-level pages at www.youtube.com and www.twitch.tv over HTTPS. It reads the current address, player and relevant parts of the page to recognize videos, Shorts, channels, collaborators, stream changes and ad indicators. It checks player state, volume, mute and available loudness information to control playback. It uses wheel, pointer and keyboard events for the controls and shortcuts. It does not record keystrokes or request your browser history.

On Chrome and Opera GX, Corvophase asks for access to these two sites at installation. Its scripting permission lets it register the bundled controls and volume guard only after you choose Agree and enable. Keep off leaves new pages untouched. In the extensions menu, open Corvophase to change this choice. Pause and reload existing player tabs to apply either change. Turning off future loads leaves your preferences in place. Firefox uses the site access granted when you load the add-on and runs automatically on both sites.

## Audio and the page

Ad muting is on by default and can be disabled in Volume. Ad detection relies on visible player signals and can miss breaks. When you use processing or metering, Corvophase works with the current player's audio samples in memory. It does not save recordings, upload sound, access your microphone or capture the rest of your tab or system audio.

A small script works alongside the website’s player to check volume increases and read available YouTube player information. The website can observe player changes and interactions on its own page. A closed control panel helps limit ordinary page access to the controls. It does not make activity on the page confidential. Use non-sensitive profile labels. YouTube, Twitch and your browser handle their own data under their own policies.

## What is saved

The storage permission lets the extension save settings locally in this browser profile. YouTube and Shorts share one set. Twitch has a separate set. These can include volume limits, the remembered level, mute and display preferences, panel position, keyboard and wheel choices, audio settings, saved EQ, and pins and profiles with channel identifiers and names. Restoring a backup can leave one local undo copy of the prior settings.

The interface follows your browser language unless you choose a language in Display. A manual language choice is encrypted in this extension’s local storage and shared between the supported sites in the same browser profile. It stays separate from site backups. Choosing Browser default removes the saved language choice. Private tabs neither read nor write the normal language choice. All translations come with the extension.

Corvophase encrypts saved settings, profile and undo data, and panel positions with AES-GCM. The browser stores the installation key in the extension's own IndexedDB. The site storage keys and record revisions remain visible. Encryption does not protect against someone who can use your browser profile. In an existing installation, RC2 records are converted separately on the first successful read for each site. Until then, older records can still be unencrypted. If the key is lost, recovery requires a separate backup.

A background component checks the sending tab’s site and orders changes to shared site preferences across tabs. Panel placement is saved separately. The extension uses local extension storage, with no cloud sync by Corvophase. It does not keep a list of watched videos. If you allow the extension in a private window, it keeps the private tab’s settings in memory only. Files you download can still remain on disk.

## Diagnostics and files you control

Monitor holds up to 120 events in the current tab. These can include elapsed times, numbered players, playback and ad transitions, adjustments and processing levels. Monitor can also show a local diagnostic snapshot with player levels, control counts, storage status, audio settings and error codes. It clears when you close Diagnostics or leave Monitor. The snapshot stays local unless you copy and share it. You can pause or clear the log. Reloading the page or closing the tab ends that log.

Downloaded files are unencrypted. Export log creates a readable JSON file with the site, build, events and current player state. It excludes page addresses, media identifiers, profile and channel names, and audio. Export JSON in Profiles creates a separate backup that includes saved channel identifiers, profile names and settings. Download names include the site and export time. Review files before sharing. An import reads a file you choose and asks for confirmation before applying it. Corvophase never sends the file anywhere.

## Your choices and deletion

You can switch off Remember my last adjustment, unpin levels, remove channels in Profiles and reset the panel position in Display. A previous settings snapshot may remain until the next restore, an undo or removal of extension data. Normally, saved settings persist until changed or the extension is removed. Temporary developer installs can keep data after removal. If necessary, clear both local extension storage and the extension’s IndexedDB through the browser’s extension developer tools. Removing the key alone can permanently lock existing settings. Delete downloaded copies separately.

Earlier versions kept settings in website storage. RC2 and later versions leave those records untouched. If you want to remove them, back them up first. Clearing website data can also sign you out and remove unrelated settings. It is separate from clearing Corvophase extension data.

## Limited Use

Corvophase uses information from Google APIs only to provide its playback controls. This use complies with the Chrome Web Store User Data Policy, including the Limited Use requirements. Corvophase does not sell data or use it to serve ads, build unrelated profiles, or assess creditworthiness.

## Questions and changes

For general questions, visit [GitHub Issues](https://github.com/OssariumLabs/Corvophase/issues). GitHub Issues are public. Leave out personal information, settings backups, raw logs and screenshots that identify you.

You do not need to upload anything to ask a question. GitHub and Ko-fi are separate services you may choose to visit. Their terms and privacy policies apply there. No donation or support account is required to use the extension. Changes to data handling will be described in a revised policy with the applicable build and date.
