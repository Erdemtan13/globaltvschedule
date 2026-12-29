# Global TV Schedule

> A serverless, zero-maintenance-ambition platform for worldwide television discovery.

Global TV Schedule brings programme guides and live streams together in one lightweight, browser-based interface.

## Key capabilities

| Capability | Description |
|---|---|
| Global coverage | Browse channels and schedules by country |
| Live playback | Watch available streams in the built-in player |
| Instant search | Find channels and shows |
| Brand fallback system | No logo? A colored letter square steps in |
| Advanced failure visualisation | Problem channels are marked **DEAD x_x** |

## System architecture

```mermaid
flowchart LR
    A[IPTV-EPG.org guides] --> B[GitHub Actions]
    B --> C[GitHub Pages]
    C --> E[Your browser]
    D[iptv-org playlists] --> E
    F[TVMaze backup] --> E
```

## Deployment pipeline

```mermaid
flowchart TD
    A([Push or 6-hour timer]) --> B[Download guides]
    B --> C[Package site]
    C --> D([Publish to GitHub Pages])
```

## Channel status logic

```mermaid
flowchart TD
    A{Has a stream link?}
    A -- Yes --> B{Did playback fail?}
    B -- Yes --> X[DEAD x_x]
    B -- No --> Y[Available to try]
    A -- No --> C{Guide loaded but no listing?}
    C -- Yes --> X
    C -- No --> Z[Shown normally]
```

## Getting started

1. Upload the project to a public GitHub repository.
2. Set **Settings → Pages → Source** to **GitHub Actions**.
3. Run **Update TV site** from the **Actions** tab.

To use your own curated channels instead of iptv-org, add them to `channels.m3u`.

## Data partners (they don't know that)

Independent third-party sources, with no affiliation or endorsement: [IPTV-EPG.org](https://iptv-epg.org/guides), [iptv-org](https://github.com/iptv-org/iptv) and [TVMaze](https://www.tvmaze.com) (CC BY-SA).

## Disclaimer

Stream availability and schedule accuracy are not guaranteed. This project hosts no video. A publicly listed stream is not necessarily licensed, and rights holders can request removal by opening an issue.
