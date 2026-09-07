# FAQ

## Does NetWatch include movies or TV channels?

No. NetWatch displays metadata and searches the Prowlarr indexers configured by the user.

## Is Prowlarr required?

Yes. It is NetWatch's indexer interface. Configure and test at least one indexer in Prowlarr.

## Is a VPN required?

Yes. NetWatch requires a compatible full-tunnel WireGuard configuration for its managed backend network. A Windows host VPN is optional.

## Which API keys are required?

TMDB and Prowlarr are required. OpenSubtitles and SubDL are optional. Check the current [requirements](https://github.com/69kenji/netwatch#requirements) for accepted key formats.

## Can Android work without the Windows app?

No. The Android app is a LAN companion. The paired PC performs metadata lookup, release discovery, torrent streaming, VPN routing, subtitle lookup, and Keep Watching storage.

## Can I use the Android app away from home?

NetWatch Remote Access is designed for a reachable private LAN. It is not an Internet-facing relay or cloud service.

## Why can the phone not see the PC?

The devices may be on different networks, guest Wi-Fi may isolate clients, the wrong PC interface may be selected, or a firewall may block the configured port. See [[Pairing and Remote Access]].

## Why did pairing stop working?

Pairing QR codes expire after five minutes and work once. A changed PC address or identity also requires a new pairing.

## Can I close the Windows window while using Android?

Yes. Set **On Close → Minimize to tray**. The NetWatch process and managed runtime remain available. Use **Exit NetWatch** from the tray menu when you want to stop them.

## Where is Keep Watching stored?

It is stored locally by the Windows app and shared with the Android companion. Android does not keep an independent history database. Disabling Keep Watching deletes its cache.

## Why does resume choose a different release?

NetWatch performs a fresh search and selects the first result allowed by **Default quality**. It does not keep the previous torrent name or magnet in Keep Watching.

## Are downloaded subtitles permanent?

No. External subtitle files are cached for playback and removed during cleanup.

## Do Windows and Android use the same version number?

No. They are released independently. Android release notes state the minimum compatible Windows version.

## Where should I report a problem?

Use [Windows issues](https://github.com/69kenji/netwatch/issues) for the PC application and [Android issues](https://github.com/69kenji/NetWatch-Android/issues) for the companion. For security problems, follow [[Privacy and Security]] instead of opening a public issue.

