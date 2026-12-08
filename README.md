# IPTV Channel Logos

Reusable channel logos for IPTV playlists and program guides. Each style directory (currently just `flat/`) contains wide PNGs with transparent backgrounds for genres, decades, music, and other themed channels.

<p>
  <img src="flat/horror.png" alt="Horror channel logo" width="200">
  <img src="flat/space.png" alt="Space channel logo" width="200">
  <img src="flat/classic-tv.png" alt="Classic TV channel logo" width="200">
</p>

These are designed to work on a variety of client app backgrounds, including white, Channels DVR purple, Jellyfin blue, Plex graphite, and black.

<p>
  <img src="logo-preview.png" alt="Preview of logos on various backgrounds" width="600">
</p>

## Use with IPTV software

IPTV software such as [Moirai](https://moirai.tv), [ErsatzTV](https://ersatztv.org/), [Tunarr](https://tunarr.com/), or similar can use this directly. Select the file in the channel's configuration to upload it at let the software serve it in its generated M3U playlist.

## Use in a manual M3U playlist

Host the PNG at a URL your IPTV player can reach and set that URL as the channel's `tvg-logo`. Replace both example URLs with your logo and stream URLs. [Kodi IPTV Simple documentation](https://github.com/kodi-pvr/pvr.iptvsimple#supported-m3u-and-xmltv-elements)

```m3u
#EXTM3U
#EXTINF:-1 tvg-logo="https://example.com/flat/horror.png",Horror
https://example.com/live/horror.m3u8
```

## License and attribution

The artwork is available under the Creative Commons Attribution-ShareAlike 4.0 International license. When sharing a logo, credit **IPTV Channel Logos**, link to the license, and indicate any changes. If you share an adaptation, use the same license or a compatible license. [License deed](https://creativecommons.org/licenses/by-sa/4.0/) · [Full license text](LICENSE)

> “Horror” by IPTV Channel Logos, cropped from the [original](flat/horror.png). [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
