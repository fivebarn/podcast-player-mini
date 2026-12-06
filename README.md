# podcast-player-mini

A one-screen, tap-only podcast player for a toddler. One row per episode: album art, podcast name and title, and a play button on the right. Tap a row to play, tap again to pause. When an episode ends it stops and waits for the next tap.

Live page: https://fivebarn.github.io/podcast-player-mini/

## 1. Put it on the iPhone

1. Turn on GitHub Pages: **Settings > Pages**, deploy from branch `main`, folder `/ (root)`. (Free accounts need a public repo.)
2. Open the link above in Safari on the iPhone.
3. Optional: **Share > Add to Home Screen**. The Home Screen version has no Safari toolbar, which leaves less to lock down. If the page looks out of date after an update, delete the icon and add it again.

## 2. Set up Guided Access (one time)

Guided Access locks the iPhone to one app until you enter a passcode.

1. Open **Settings > Accessibility > Guided Access** and turn it on.
2. Tap **Passcode Settings > Set Guided Access Passcode**. Pick a passcode the child won't guess. Leave Face ID / Touch ID off for ending a session.
3. Tap **Display Auto-Lock** and choose how long until the screen turns off during a session.
4. Go back to **Settings > Accessibility > Accessibility Shortcut** and choose **Guided Access**, so a triple-click of the side button starts it.

## 3. Start a session

1. Open the player (Safari tab or Home Screen icon).
2. Start the volume where you want it first, by playing an episode and setting the volume. Then pause.
3. Triple-click the side button. If a menu appears, tap **Guided Access**.
4. Tap **Options** (bottom left) and set:
   - **Side Button**: off (called **Sleep/Wake Button** on older iOS)
   - **Volume Buttons**: off
   - **Motion**: off
   - **Keyboards**: off
   - **Touch**: leave ON, or the child can't tap anything
5. Tap **Done**, then **Start** (top right). Enter the passcode if asked.

If you use the Safari tab instead of the Home Screen icon, also circle the address bar and the bottom toolbar on the setup screen before tapping **Start**, so they ignore touches. In Safari you can also tap **aA > Hide Toolbar**.

**Screen off:** with Guided Access running, the screen turns off by itself after the Display Auto-Lock time, and waking it does not require your phone passcode. Audio should keep playing with the screen off. Test this with a real episode before handing the phone over.

**End a session:** triple-click the side button, enter the Guided Access passcode, tap **End**.

## 4. Optional: one-tap Shortcut (open the page, then start Guided Access)

A two-step Shortcut that opens the page in Safari and then starts Guided Access.

Before you build it: finish section 2. The Shortcut uses your saved Guided Access settings, so set the passcode and Options once by hand first (section 3).

Build it:

1. Open the **Shortcuts** app, tap **+** to make a new shortcut, and name it `Story Time`.
2. Add the action **Open URLs** (search "Open URL"). Set the URL to `https://fivebarn.github.io/podcast-player-mini/`. This opens Safari on the page.
3. Add the action **Wait** and set it to 3 seconds, so Safari is in front before the next step.
4. Add the action **Start Guided Access** (search "Guided Access").
5. Tap **Done**, then run it once and check that Guided Access starts in Safari.

Run it with one tap:

- Tap the shortcut's **⋯ > Share (or Details) > Add to Home Screen** to put a "Story Time" icon on the Home Screen.
- Or assign it to the **Action button**, **Back Tap** (Settings > Accessibility > Touch > Back Tap), or say "Hey Siri, Story Time".

Notes:

- Guided Access starts on whatever app is in front, so if it starts too early, raise the Wait to 5 seconds.
- The Shortcut opens the page in Safari, not the Home Screen icon, so the Safari toolbar is visible. Circle it out as described in section 3, or use **aA > Hide Toolbar**.
- If the Start Guided Access action does nothing, the triple-click method in section 3 always works.

## Change the episodes

Edit the `EPISODES` list near the top of the script in `index.html`. Each entry needs:

- `title`: shown on the row
- `art`: cover image URL
- `url`: direct MP3 link
- `show` (optional): overrides the podcast name set in `SHOW`

Find a show's MP3 links with `https://itunes.apple.com/lookup?id=<podcast id>&entity=podcastEpisode&limit=200` (use `episodeUrl` and `artworkUrl600`).

Audio streams from the podcast's own host. Nothing is copied or stored here.

## Reference

Apple's Guided Access guide: https://support.apple.com/en-us/ht202612
