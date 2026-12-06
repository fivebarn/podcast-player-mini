# podcast-player-mini

A one-screen, tap-only podcast player for a toddler. One row per episode. The child taps the **album art** to play, and taps it again to pause. Each episode stops when it ends and waits for the next tap.

The rest of each row is for the adult: podcast and episode title, time left, and a restart button.

Live page: https://fivebarn.github.io/podcast-player-mini/

<img src="Story%20Time.png" alt="The player: one row per episode with album art, title and a play button" width="300">

## Set up

**1. Set up Guided Access (once).** On the iPhone:

1. **Settings > Accessibility > Guided Access**: turn on, then **Passcode Settings > Set Guided Access Passcode**.
2. Set **Display Auto-Lock** to how long until the screen turns off during a session.
3. **Settings > Accessibility > Accessibility Shortcut**: choose **Guided Access**.

**2. Lock the options (once).** Open the page in Safari, set the volume, then triple-click the side button and tap **Options**:

- Side Button: **off**
- Volume Buttons: **off**
- Motion: **off**
- Keyboards: **off**
- Touch: leave **on**

Circle Safari's address bar and bottom toolbar so they ignore touches (or use **aA > Hide Toolbar**). Tap **Done**, then **Start**. These settings are remembered for next time.

**3. Make the one-tap Shortcut.** In the Shortcuts app, create a shortcut named `Mini Podcast` with three actions:

1. **Open URLs**: `https://fivebarn.github.io/podcast-player-mini/`
2. **Wait**: 3 seconds
3. **Start Guided Access**

<img src="Shortcut.png" alt="The Mini Podcast shortcut: Open URL, Wait 3 seconds, Start Guided Access" width="300">

Add it to the Home Screen from the shortcut's details, or assign it to the Action button, Back Tap, or Siri.

## Use it

- Tap the **Mini Podcast** shortcut. The page opens and Guided Access starts.
- Episodes resume where they left off. Each row shows the time left and a progress bar along its bottom edge.
- To start an episode over, **press and hold** the restart button (circle arrow, labeled "hold") for a second. It only appears once an episode has been played. A quick tap does nothing, so toddler taps don't restart it.
- The screen sleeps by itself after the auto-lock time, and audio keeps playing.
- To end: triple-click the side button, enter the passcode, tap **End**.

## Change the episodes

Edit the `EPISODES` list at the top of the script in `index.html`. Each entry has:

- `title`: shown on the row
- `art`: cover image URL
- `url`: direct MP3 link
- `show` (optional): overrides the podcast name set in `SHOW`

To find a show's MP3 and image links, open `https://itunes.apple.com/lookup?id=<podcast id>&entity=podcastEpisode&limit=200` and use `episodeUrl` and `artworkUrl600`. Audio streams from the podcast's own host. Nothing is copied or stored here.

If the page looks out of date after an update, reload it in Safari, or delete and re-add the Home Screen icon.

Apple's Guided Access guide: https://support.apple.com/en-us/ht202612
