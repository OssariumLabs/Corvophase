# Getting started with Corvophase

These controls describe **3.0.0 RC3** for desktop Chrome, Opera GX and Firefox. If you have a test build, follow the installation instructions that came with it. The [project page](README.md) will list official downloads when available.

## Before playback

Pause any open players. For Chrome and Opera GX, open Corvophase in the extensions menu and review the local data use. **Agree and enable** starts controls on future page loads. **Keep off** leaves new pages without Corvophase volume limits. Return to the same screen to change your choice. Pause and reload all open YouTube and Twitch tabs after either change. Firefox starts automatically on supported pages when you load the temporary add-on.

On either build, controls apply only to supported players. A browser that denies site access can prevent Corvophase from starting.

## First listen

1. Pause playback and turn down your device output before your first listening check.
2. Open a video, Short or stream on the desktop website. Press **Alt+N** or click the raven in the player controls.
3. In **Volume**, enter a percentage in **Exact level** and choose **Set**. For a quiet start, try **0.50**. This means half of one percent.
4. Resume at a comfortable level. To check the wheel, move the pointer over the picture. From 0.50%, one downward tick should give you 0.40% with default settings.

| Default control | Action |
| --- | --- |
| Wheel | Adjust by 0.10 percentage points |
| Alt + wheel | Adjust by 0.01 percentage points |
| Shift + wheel | Adjust by 1.00 percentage point |
| Hold Q | Temporarily reduce the level by 20 dB |
| Alt + N | Open or close the controls |

Change the steps and Quick Quiet key in **Volume**. On Shorts, scroll beside the picture to browse or disable wheel volume on Shorts. On Twitch, an interactive overlay can intercept the wheel. Enable **Wheel through Twitch overlays** if needed, then turn it off to interact with the overlay again.

## Why does it stop at 1%?

The **startup ceiling** limits the starting level, including channel pins. **YouTube max** also caps changes during playback. Both default to 1%. Twitch has its own settings. Raising a limit allows a higher level, so make changes gradually and set the exact level separately.

If the speaker icon shows mute, check the player’s mute state as well. A temporary ad mute clears after the extension detects the end of the break. Ad detection depends on the site.

## Save a channel setup

Open **Profiles**, check the selected creator, and choose which settings to save. For a collaboration, select the creator you want to use if several appear. Set a starting level if desired and save the profile. The startup ceiling still applies.

**On** describes this player. **Auto On** controls future playback. A channel can inherit the site setting or override it. Sound, Auto Level and EQ each have their own switch. Turning processing off can make playback louder.

YouTube and Shorts share settings. Twitch keeps its own. Before changing builds, use **Profiles → Export JSON** on each site. Keep both files private. When the same installation is updated, RC3 encrypts existing RC2 settings the first time it loads on each site. A separate install may start fresh. Losing the local key prevents recovery from the encrypted records alone. To restore, use **Import JSON** on the matching site and review the preview. Import respects stricter local limits.

## Something went wrong?

Pause playback if the sound jumps. Note the browser, version, site, last action, displayed percentage and what you heard. Check for a second volume extension or an older copy running at the same time. Reloading the tab clears the event history.

[Open a support issue](https://github.com/OssariumLabs/Corvophase/issues/new/choose) with a short description. A settings backup can identify channels. A Monitor export is a separate diagnostic file. Keep both private. If you received a private test build, you can contact the person who shared it directly.

[Project overview](README.md) · [Privacy](PRIVACY.md) · [License](LICENSE.txt)
