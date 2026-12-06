# podcast-player-mini

A one-screen, tap-only podcast player for a toddler. Big tiles, tap to play, tap again to pause. When an episode ends it stops and waits for the next tap.

## Use it

1. Turn on GitHub Pages: **Settings > Pages**, deploy from branch `main`, folder `/ (root)`.
2. Open the Pages link in Safari on the iPhone, tap **Share > Add to Home Screen**.
3. Open it from the Home Screen, then lock it with Guided Access (triple-click the side button).
   - Options: turn **Side Button** and **Volume Buttons** off. Set the volume first.
   - The page itself has nothing to scroll or swipe to, so there is little to circle.
   - Set **Display Auto-Lock** in Guided Access settings to control when the screen turns off. Audio should keep playing with the screen off. Test this with a real episode.

## Change the episodes

Edit the `EPISODES` list near the top of the script in `index.html`. Each entry needs:

- `title`: shown as a small caption
- `art`: cover image URL
- `url`: direct MP3 link

Find a show's MP3 links with `https://itunes.apple.com/lookup?id=<podcast id>&entity=podcastEpisode&limit=200` (use `episodeUrl` and `artworkUrl600`). With 3 or more entries the tiles switch to two columns.

Audio streams from the podcast's own host. Nothing is copied or stored here.
