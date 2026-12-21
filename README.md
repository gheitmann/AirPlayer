# AirPlayer for MediaPortal 1.39

Unofficial MediaPortal 1.39 port of **AirPlayer 0.5.0** (ShairportSharp / AirPlay
receiver by Mike Chapman / Sieds Tilstra).

## Status

| Item | Value |
|---|---|
| Version | 0.5.0.999 (port package) |
| Package | `AirPlayer-0.5.0.999-MP139.mpe1`, 4,110,663 bytes, 11 entries |
| Platform | AnyCPU assemblies, MediaPortal 1.39 x86 and x64 |
| Client test | x64 and x86: package installs, `AirPlayer.dll` loads and starts, MediaPortal log 0 errors; `data/log/AirPlay.log` reports `AirPlay Server: Stopping due to missing Bonjour` because Apple Bonjour is not installed on the test machine |
| Extension GUID | original package GUID retained |

## Changes

- All managed projects retargeted to .NET 4.7.2 and MediaPortal 1.39 assemblies
  (`Core`, `Utils`, `Common.Utils`, `Dialogs`); x86 platform target removed.
- Third-party assemblies bundled in `%Plugins%\process`: `ShairportSharp.dll`,
  `AirPlayer.Common.dll`, `DirectShowWrapper.dll`, `ZeroconfService.dll`
  (ILONLY flag restored for AnyCPU), `BouncyCastle.Crypto.dll`, `DirectShowLib.dll`,
  `log4net.dll`.
- Replaced the missing RSA private key placeholder in `RSAKey.cs` with a
  generated 2048-bit RSA key so the project compiles and AirPlay pairing has a key.
- Bonjour failures (`dnssd.dll` missing) during remote discovery and service
  publication are caught and logged instead of aborting plugin startup.
- Added `AirplayPhotoWindow.xml` for Titan in addition to DefaultWideHD.

## Requirements and limits

- **Apple Bonjour must be installed** for mDNS publication/discovery; without
  it the plugin starts and logs the missing Bonjour dependency, but AirPlay
  clients cannot discover it. Actual audio/photo streaming was not tested in this
  environment (no Bonjour service; no AirPlay sender).
- Configuration dialog was not exercised headlessly.

## Origin

Source snapshot of ShairportSharp / AirPlayer 0.5.0 (archived CodePlex project
mirrors). See `NOTICE.md`.
