<p align="center">
  <img src="screenshots/title_logo.png" alt="Cinderbound" width="525">
</p>

<p align="center"><strong>A dark fantasy auto-battler RPG for Anki Desktop</strong></p>

<p align="center">
  <a href="https://github.com/ryanburrett/Cinderbound-Releases/releases/tag/alpha-0.4.2"><img src="https://img.shields.io/badge/Alpha-0.4.2-a64921" alt="Alpha 0.4.2"></a>
  <img src="https://img.shields.io/badge/Anki_Desktop-Windows-346890" alt="Anki Desktop for Windows">
  <a href="#source-and-licence"><img src="https://img.shields.io/badge/Code-AGPLv3-50664b" alt="Code licensed under AGPLv3"></a>
</p>

<p align="center">
  <strong><a href="https://ankiweb.net/shared/info/600518460">Get Cinderbound on AnkiWeb</a></strong> Â· <code>600518460</code> Â·
  <a href="#installation">Installation</a> Â·
  <a href="CHANGELOG.md">Patch notes</a> Â·
  <a href="#report-a-bug">Report a bug</a>
</p>

At the first milepost, a clerk asks how to spell your name. Heâ€™s already filled in what you owe.

In **Cinderbound**, your Anki reviews pay for the journey across Vael. Start with **7 Welcome Turns** (1,000 Gold upfront plus six 450 Gold Turn Pay packets). At the default pace, every **50 eligible reviews** earns another Turn. Spend one to travel to the next location, or save your Turns for the end of a study session.

![Cinderbound title screen with snow falling across the Ashen Snowfields and a crackling campfire](screenshots/alpha-0.4.2/title_snow.webp)

## Installation

**Windows Â· Anki Desktop 26.11+ Â· 1 GiB of free space**

The installer is about 5.8 MiB. The first launch downloads another 458 MiB of game files from GitHub. You can keep studying during the download.

1. In Anki, open **Tools â†’ Add-ons â†’ Get Add-ons**. Paste the [AnkiWeb add-on code](https://ankiweb.net/shared/info/600518460) `600518460` and click **OK**.
2. Restart Anki, open your profile and choose **Download game files** when prompted.
3. Open **Tools â†’ Cinderbound â†’ Settingsâ€¦ â†’ Tracked decks**. Select the decks that should earn rewards and save your settings.
4. Once the files are ready, press **Ctrl+Shift+G** or choose **Tools â†’ Cinderbound â†’ Open Cinderbound â†’ Begin Journey**.

**Manual installation.** If you prefer GitHub, [download cinderbound.ankiaddon](https://github.com/ryanburrett/Cinderbound-Releases/releases/download/alpha-0.4.2/cinderbound.ankiaddon) and choose **Tools â†’ Add-ons â†’ Install from file** instead of step 1. Use only one installation method.

**Alpha release.** Balance and progression may change, some illustrations are temporary, and future updates may affect saves. [Back up your adventure](#how-do-i-back-up-my-save) before updating.

## While you study

Anki schedules your cards as usual. The thin Flow bar shows your study Gold bonus. When **Turn Ready** appears, click it to visit Camp or carry on reviewing. You can change the shortcut, move the bar and set the pace to 20, 50 or 100 reviews per Turn in **Tools â†’ Cinderbound â†’ Settingsâ€¦**.

![An Anki review with the Flow bar across the top and Turn Ready in the upper right](screenshots/alpha-0.1.2/reviewer_hud.png)

## On the road

Your first fight is solo. Rescue a companion for free in the Cave that follows. From then on, you choose the road together. Do you take a Shrine Brand or heal before the next fight? Spend your last Skeleton Key now or carry it into the next Region?

<p align="center">
  <a href="screenshots/alpha-0.1.2/map.jpg"><img src="screenshots/alpha-0.1.2/map.jpg" width="680" alt="Branching routes through the Snowfields"></a>
</p>

<p align="center">
  <a href="screenshots/alpha-0.4.2/noticeboard_bounty.webp"><img src="screenshots/alpha-0.4.2/noticeboard_bounty.webp" width="49%" alt="Pulling a Wanted bounty notice off the 3D Wayfarerâ€™s Tavern noticeboard"></a>
  <a href="screenshots/alpha-0.4.2/dice_roll.webp"><img src="screenshots/alpha-0.4.2/dice_roll.webp" width="49%" alt="Rolling bone dice in a Higher or Lower wager at the 3D Tavern dice table"></a>
</p>

**Choose your route.** Rest and search the packs at an abandoned campfire, solve a Wardenâ€™s lock for Tonics, pull hire notices and an early first-draft Warden bounty off the 3D noticeboard, or try your luck at the 3D Tavern dice table. Returning to Camp between encounters is free.

**Prepare for automatic combat.** Inspect enemy skills and cooldowns, pick your front row and assign Tonics before the fight. Watch at 1Ã—, 2Ã— or 4Ã—, or skip to the result. Open **Camp Menu â†’ History** to browse every encounter in your save and **Watch Replay** for any past battle.

<p align="center">
  <a href="screenshots/alpha-0.4.2/battle_action.webp"><img src="screenshots/alpha-0.4.2/battle_action.webp" width="49%" alt="A Fighter and Wizard battling a Brute and Marksman with animated skills and live battle log"></a>
  <a href="screenshots/alpha-0.2.0/mastery.jpg"><img src="screenshots/alpha-0.2.0/mastery.jpg" width="49%" alt="Rogue Mastery comparing Viper Strike and Quick Cut with Preview skill"></a>
</p>

**Build your hero.** Play a Fighter, Rogue, Ranger, Wizard or Cleric. Each class has three specialisations. Preview skills directly from Class Mastery after 50 eligible reviews and choose your first specialisation at 500. Spending Turns never reduces Mastery. Companions gain experience by travelling with you.

**Face 50 Continent Bosses.** Each Continent spans five Regions across 8 Story Acts. Along the way, look for 12 Named Legendaries with unique effects. Reforge a favourite at the Anvil to keep it useful as you travel.

![A green Uncommon reward beside a Legendary Vellâ€™s Mantle with its hovered tooltip](screenshots/alpha-0.4.2/legendary_loot_tooltip.png)

## Frequently asked questions

### Which reviews count?

Tracking starts when you select your decks. Earlier reviews and answers faster than 0.8 seconds donâ€™t count. Cards in filtered decks use their home deck.

### Can I study on mobile?

Yes. Sync your reviews back to Anki Desktop for credit on eligible reviews from the last 60 days. New or moved cards may miss credit if their deck history is unclear. The game itself runs on Windows desktop.

### Can I play offline?

Yes, once the game files are installed. If 3D Camp runs slowly, switch to **Balanced** or **Low** in **Tools â†’ Cinderbound â†’ Settingsâ€¦ â†’ Game** (or **2D Camp** in the Camp menu). Music is off by default and reviews stay silent.

### What happens if my party falls?

You return to the start of the same Region at full health. You lose carried Tonics and Shrine Brands. Your equipment, companions, Mastery, currencies and everything in the Iron Chest stay safe.

### How do I back up my save?

Each Anki profile has one adventure on this computer. Anki sync does **not** transfer your game save. In **Tools â†’ Add-ons**, select Cinderbound and choose **View Files**. Leave that folder open, close Anki and copy the entire **user_files** folder somewhere safe.

### How do I update?

Back up your save first. For an AnkiWeb installation, choose **Tools â†’ Add-ons â†’ Check for Updates** and restart Anki after updating. *(Upgrading on Windows from Alpha 0.1.1â€“0.1.4? Hold **Shift** while opening Anki once before updating â€” Alpha 0.1.5 fixes this permanently for future updates.)*

For a GitHub installation, download the new **.ankiaddon** from [Releases](https://github.com/ryanburrett/Cinderbound-Releases/releases) and install it over your existing copy. Restart Anki. Alpha 0.4.2 uses the Alpha 0.4.0 media pack set (458 MiB fresh; unchanged packs are reused locally on upgrade). Cinderbound prompts before updating media, automatically backs up and upgrades your existing save, and cleans up superseded files automatically.

## Report a bug

[Open a GitHub issue](https://github.com/ryanburrett/Cinderbound-Releases/issues/new) with your Cinderbound and Anki versions, your Continent and Region, what you did and what happened. For installation problems, include the step that failed and the error message. Crop personal card, deck and profile details out of screenshots.

## Support Cinderbound

If youâ€™re enjoying Cinderbound and would like to support development, you can buy me a coffee.

[![Buy me a coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=DeltaRyan&button_colour=FFDD00&font_colour=000000&font_family=Poppins&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/DeltaRyan)

## Source and licence

[Download the Alpha 0.4.2 source archive](https://github.com/ryanburrett/Cinderbound-Releases/releases/download/alpha-0.4.2/cinderbound-source.zip) to inspect or rebuild the add-on. The archive includes the editable game files, build instructions and third-party notices.

Cinderboundâ€™s original program code is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0-only)**. Third-party components retain their respective licences.
