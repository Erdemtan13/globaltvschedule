# Global TV Schedule

A website that shows TV schedules for channels around the world.

## What it does

- Shows what's on by country and date, in your local time
- Lets you search for channels and shows
- Shows channel logos, or a colored letter square when there's no logo
- Plays live streams in a built-in player, for channels the site owner has added
- Marks problem channels in red with **DEAD x_x**

## What "DEAD x_x" means

For a channel with a stream, it means the stream didn't play when you tried it. For a channel without one, it means no schedule was found for that date. The channel may still be on air.

## Where the data comes from

- Schedules: [IPTV-EPG.org](https://iptv-epg.org/guides), with [TVMaze](https://www.tvmaze.com) (CC BY-SA) as a backup
- Default channel list and logos: [iptv-org](https://github.com/iptv-org/database)

GitHub Actions is set to refresh the guides every 6 hours. US schedules come from TVMaze, so coverage there is more limited.

## Adding channels

Add two lines per channel to `channels.m3u`:

```
#EXTINF:-1 tvg-id="SRF1.ch" tvg-logo="https://example.com/logo.png",SRF 1
https://your-stream-link.m3u8
```

Only add streams you have permission to share. This file is public, so never include links with passwords.

## Good to know

Some streams won't play in a browser even if they work in other players. Schedules may be incomplete or out of date.
