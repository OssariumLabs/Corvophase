# Getting started with Corvophase

This guide covers **Corvophase 3.1.1** on desktop. See the [patch notes](CHANGELOG.md) and [project page](README.md) for changes and browser availability.

## Before playback

If you’re switching from a test copy, [back up both sites](#back-up-and-restore-settings) before disabling the old copy. Run only one copy at a time.

**Chrome and Opera GX** — Pause playback and open Corvophase in the extensions menu. Review how it uses local data. Choose **Agree and enable** to activate controls on future page loads. **Keep off** leaves new pages without Corvophase volume limits. You can change this choice from the same menu. Pause and reload all open YouTube and Twitch tabs after a change.

**Firefox** — If you have the temporary add-on, controls start automatically on supported pages when you load it.

Corvophase needs permission to run on the site you’re using. If the panel doesn’t appear, check site access in your browser’s extension settings.

## Change the language

Press **Alt+N → Display → Language**. Choose a language to switch immediately across YouTube, Shorts and Twitch. To reset it, open the **fourth tab** and select the **first option** in the top menu. This removes the saved override and restores **Browser default**.

The choice stays in this browser profile. Private tabs keep their choice in memory only. Audio settings remain separate by site. [Suggest a translation](translations/README.md) if you spot a phrase we could improve.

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

If the player is muted, check its speaker button. **Mute detected ads** is on by default. Corvophase restores your listening level when it detects the end of a break. Detection can miss breaks. You can turn this setting off in **Volume**.

## Save a channel setup

Open **Profiles**, check the selected creator, and choose which settings to save. For a collaboration, select the creator you want to use if several appear. Set a starting level if desired and save the profile. The startup ceiling still applies.

**On** describes this player. **Auto On** controls future playback. A channel can inherit the site setting or override it. Sound, Auto Level and EQ each have their own switch. Turning processing off can make playback louder.

## Back up and restore settings

YouTube and Shorts share settings. Twitch keeps its own.

1. Open **Profiles → Export JSON** once on YouTube and once on Twitch. Keep both files private. They’re unencrypted and can include channel names and IDs.
2. To restore a backup, open **Profiles → Import JSON** on the matching site. Review the preview and confirm. Stricter local volume limits still apply.

Corvophase encrypts saved preferences in your browser. An update to the same installation converts older RC2 settings on the first successful read for each site. A separate installation may start fresh. If the browser loses the encryption key, you’ll need a backup to recover those settings.

## Share an EQ curve

Use the [community EQ form](eq/README.md) to share ten band settings or try a curve by entering its values manually. Keep your full profile backup private.

## Something went wrong?

**Monitor → Diagnostics** shows a local snapshot of the current player, including audio errors. **Refresh** updates it. **Close** clears the text and leaves the event history intact. Switching tabs in the panel also clears the snapshot. Expand **Storage and privacy** under Monitor for a summary of local data.

Pause playback if the sound jumps. Note the browser, version, site, last action, displayed percentage and what you heard. Check for a second volume extension or an older copy running at the same time. Reloading the tab clears the event history.

[Open a support issue](https://github.com/OssariumLabs/Corvophase/issues/new/choose) with a short description. A settings backup can identify channels. A Monitor export is a separate diagnostic file. Keep both private.

[Project overview](README.md) · [Privacy](PRIVACY.md) · [License](LICENSE.txt)
