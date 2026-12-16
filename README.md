# KWS — Keyword Searcher & VOD Downloader

Search VOD chat logs for keywords and jump straight to the moment — or find moments by **sound** with Audio Search.

Keyword search and VOD download on **Twitch · Kick · SOOP · CHZZK · YouTube**, plus keyword search on **TikTok** (through StreamRecorder's recordings).
*YouTube download runs through the KWS Audio engine (Windows PC) — it sets up yt-dlp by itself.*

### 🆕 Audio Search
Scans recorded streams on **SR** (StreamRecorder) and **LSR** (LiveStreamRecorder) by audio, so it also works on platforms with no chat logs (TikTok, PandaTV, etc.).
*Audio engine: Windows PC only.*

## Download
**[⬇ Download the latest version (KWS.zip)](https://github.com/HLGX/KWS/releases/latest/download/KWS.zip)**

Older versions and change notes: [Releases](https://github.com/HLGX/KWS/releases)

## Requirements
- PC or Mac with Google Chrome
- Audio Search and YouTube download: Windows PC only

## Install (Chrome)
1. Unzip `KWS.zip` into a folder you'll keep (don't delete it later).
2. Open `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and pick the unzipped folder.

## Update
KWS checks GitHub for new versions and shows a banner in the side panel (or press **Check for updates** in Settings).

To update: download the new `KWS.zip`, unzip it **over the same folder** (replace files), then press the ↻ reload button on KWS in `chrome://extensions`. Your history and settings are kept.

## Where it works
**Platforms:** twitch.tv · kick.com · sooplive.com · chzzk.naver.com · YouTube (any channel with a *Live* tab) · TikTok (streamers StreamRecorder records)

**Also on:** twitchtracker.com · streamrecorder.io (Twitch / Kick / SOOP / CHZZK / YouTube lists) · livestreamrecorder.com

## Data sources
| | Source |
|---|---|
| Twitch | Native API + Zonian + SR chat |
| Kick | Native API + KickLogz (covers sub-only VODs) |
| SOOP | Native API |
| CHZZK | Native API |
| YouTube | Native API |
| TikTok | SR chat + SR transcripts |
| Audio | SR + LSR recordings |

Logged into StreamRecorder or KickLogz? KWS uses them automatically — Premium / Pro accounts get more results.
