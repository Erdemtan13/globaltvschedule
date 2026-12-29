# Global TV Schedule

1. Upload everything in this folder to a public GitHub repository, including `.github`.
2. Settings > Pages > Source: **GitHub Actions**.
3. Actions tab > **Update TV site** > **Run workflow**.
4. Your site address appears in Settings > Pages.

Add your streams to `channels.m3u` (two lines per channel):

    #EXTINF:-1 tvg-id="SRF1.ch",SRF 1
    https://your-stream-link.m3u8

This file is public. Only add links you are allowed to share, with no passwords in them.
