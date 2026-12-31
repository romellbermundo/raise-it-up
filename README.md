# 🎶 Christian Jukebox

[![Raise It Up worship stage](./.github/readme/banner.webp)](./.github/readme/banner-full.webp)

<div align="center">

**PICK A SONG. RAISE IT UP!**

*Contemporary Christian and gospel favourites in one jukebox.*

[🌐 Open Christian Jukebox](https://romellbermundo.github.io/raise-it-up/) · [📦 Source Code](https://github.com/romellbermundo/raise-it-up)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [How It Works](#-how-it-works)
- [Features](#-features)
- [Song List](#-song-list)
- [Getting Started](#-getting-started)
- [Publishing on GitHub Pages](#-publishing-on-github-pages)
- [Under the Hood](#-under-the-hood)
- [Make It Yours](#-make-it-yours)
- [Privacy and Limitations](#-privacy-and-limitations)
- [Credits](#-credits)
- [Checkpoints](#-checkpoints)
- [Version History](#-version-history)

---

## 📖 About

**Christian Jukebox** is a small web page with 62 songs: 22 of Romell's own picks and 40 more in the same style. Press Play once and the songs keep going. Most play as lyric videos, so the music starts without a long intro.

---

## 🔄 How It Works

```text
OPEN THE PAGE
      │
      ▼
  PRESS PLAY  ◄──────────┐
      │                  │
      ▼                  │
 SONG FINISHES           │
      │                  │
      ▼                  │
 NEXT SONG LOADS ────────┘
```

---

## ✨ Features

- **▶ Autoplay next:** when a song ends, the next one starts. After the last, it loops to the first.
- **⏭ Back and Next:** move through the list.
- **🔀 Shuffle:** mix the order and start fresh.
- **👆 Tap a title:** jump straight to any song.
- **🔇 Almost no ads:** 60 of the 62 songs use a version that played without an ad when it was picked.
- **⚠ Backup videos:** if a video stops working, the jukebox tries a second version, then moves on.
- **📝 Lyric videos first:** 60 of the 62 songs use a lyric video.
- **🔎 Search:** find a song by title or artist.
- **🐟 Deep water design:** the "t" in the title is a gold cross, and a school of glowing fish circles the name. It swims faster while a song plays.
- **🎵 Two lists:** "Your songs" and "More like these".
- **📱 Made for phones:** large buttons, and on tall screens the video stays in view while you browse.
- **🔗 Share with your friends:** one tap to share or copy the link.

---

## 🎵 Song List

### Your songs

| Code | Song | Artist |
|---|---|---|
| A1 | That's Who I Praise | Brandon Lake |
| A2 | I'm So Blessed | CAIN |
| A3 | Yes He Can | CAIN |
| A4 | Build a Boat | Colton Dixon |
| A5 | For My Good | AFTR |
| A6 | Gratitude | AFTR |
| B1 | Holding On (Praise God) | Jon Reddick |
| B2 | No Fear | Jon Reddick |
| B3 | Overcomer | Mandisa |
| B4 | Stronger | Mandisa |
| B5 | Perfect | AFTR |
| B6 | God Is Good | Phil Wickham, CAIN |
| C1 | What an Awesome God | Phil Wickham |
| C2 | Holy One ♪ | Sophia Olisa |
| C3 | Fill Me Up | Tasha Cobbs Leonard |
| C4 | Revelation | Third Day |
| C5 | Soul on Fire | Third Day |
| C6 | This Is Jesus | Jordan Smith |
| D1 | You Get the Glory | JJ Hairston feat. Timothy Reddick |
| D2 | Old Church Choir | Zach Williams |
| D3 | Jesus, Take the Wheel | Carrie Underwood |
| D4 | Purpose | Justin Bieber |

### More like these

| Code | Song | Artist |
|---|---|---|
| D5 | Gratitude ♪ | Brandon Lake |
| D6 | Hard Fought Hallelujah | Brandon Lake |
| E1 | Count 'Em | Brandon Lake |
| E2 | Rise Up (Lazarus) | CAIN |
| E3 | The Commission | CAIN |
| E4 | Miracles | Colton Dixon |
| E5 | God, Turn It Around | Jon Reddick |
| E6 | I Believe It (The Life of Jesus) | Jon Reddick |
| F1 | Good Morning | Mandisa feat. TobyMac |
| F2 | Bleed the Same | Mandisa feat. TobyMac, Kirk Franklin |
| F3 | Battle Belongs | Phil Wickham |
| F4 | House of the Lord | Phil Wickham |
| F5 | This Is Our God | Phil Wickham |
| F6 | Break Every Chain | Tasha Cobbs Leonard |
| G1 | You Know My Name | Tasha Cobbs Leonard feat. Jimi Cravity |
| G2 | Cry Out to Jesus | Third Day |
| G3 | Call My Name | Third Day |
| G4 | Chain Breaker | Zach Williams |
| G5 | Fear Is a Liar | Zach Williams |
| G6 | There Was Jesus | Zach Williams, Dolly Parton |
| H1 | Less Like Me | Zach Williams |
| H2 | Goodness of God | CeCe Winans |
| H3 | That's My King | CeCe Winans |
| H4 | Believe for It | CeCe Winans |
| H5 | My Jesus | Anne Wilson |
| H6 | Good God Almighty | Crowder |
| J1 | Grave Robber | Crowder |
| J2 | Joy in the Morning | Tauren Wells |
| J3 | Hills and Valleys | Tauren Wells |
| J4 | Help Is on the Way (Maybe Midnight) | TobyMac |
| J5 | The Goodness | TobyMac, Blessing Offor |
| J6 | Brighter Days | Blessing Offor |
| K1 | Jireh | Elevation Worship, Maverick City Music |
| K2 | Praise | Elevation Worship |
| K3 | Won't He Do It | Koryn Hawthorne |
| K4 | Love Theory | Kirk Franklin |
| K5 | I Smile | Kirk Franklin |
| K6 | Holy Water | We The Kingdom feat. Tasha Cobbs Leonard |
| L1 | The River | Jordan Feliz |
| L2 | Your Way's Better | Forrest Frank |

♪ = not a lyric video. These use an official audio or performance video.

---

## 🚀 Getting Started

No install, build step or account is needed. To run it on your computer (with Python 3):

```bash
git clone https://github.com/romellbermundo/raise-it-up.git
cd raise-it-up
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). If you double-click `index.html` instead, the button opens the live site, because YouTube's player expects a web address.

---

## 🌐 Publishing on GitHub Pages

1. Make the repository **Public** (needed for Pages on the free GitHub plan).
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Pick **main** and **/ (root)**, then **Save**.
5. Wait a few minutes, then open the live link.

---

## 🔬 Under the Hood

The code lives in `index.html`: HTML, CSS and plain JavaScript.

| Piece | Job |
|---|---|
| `songs` | The list: title, artist, YouTube video ID |
| `order` | The play order, as positions in `songs` |
| `cur` | The song in the window |
| `show(i)` | Puts a song in the window |
| `pick(i)` | Shows a song and plays it |
| `step(n)` | Moves forward or back in `order`, wrapping around both ends |
| `onStateChange` | Calls `step(1)` when a video ends |
| `onError` | Skips a broken video, and stops after every song has failed |
| `sea` | The fish: `sea.on` while playing, `sea.boost` when a song is picked |
| `filter()` | Hides the songs that don't match the search |

**The key idea:** Shuffle rearranges `order`, not `songs`, so the list on screen stays put while the play order changes.

The player itself is the [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference). Where it can't load, the page falls back to a button that opens the live site at the chosen song.

---

## 🎨 Make It Yours

Add a line to `songs` in `index.html`:

```js
{title:"Song title",artist:"Artist",yt:"VIDEO_ID",pick:1},
```

- The video ID is the part after `v=` in a YouTube link.
- `pick:1` puts the song under "More like these". Leave it out for "Your songs", and keep those lines at the top of the list.

---

## 🔒 Privacy and Limitations

- The page itself asks for no sign-in and saves nothing. The embedded YouTube player follows YouTube's own privacy terms and decides when ads appear, so that can change at any time. Fonts load from Google Fonts.
- An internet connection is required to play songs.
- Videos can be removed or blocked by their owners or by region.
- Phones may pause playback when the screen locks or you switch apps.

---

## 🙏 Credits

Songs and videos belong to their artists, composers and publishers. This page only plays them through YouTube.

**Project:** Romell Bermundo, built with help from Claude.

---

## 🚩 Checkpoints

Every version is saved as its own commit. Open a link to see all the files as they were at that point.

| Version | Date | What changed | Files |
|---|---|---|---|
| v4.5.2 | Dec 29, 2026 | Purpose stays, Heal My Faith removed | [`a4d7265`](https://github.com/romellbermundo/raise-it-up/tree/a4d72655dcba3b802c3e41787fcd67939d847130) |
| v4.5.1 | Dec 29, 2026 | Purpose replaces the two Justin Bieber songs | [`0b51648`](https://github.com/romellbermundo/raise-it-up/tree/0b51648a266fab1ba381582a97f33f5260aa4ba9) |
| v4.5.0 | Dec 29, 2026 | Two Justin Bieber songs added | [`7093fd6`](https://github.com/romellbermundo/raise-it-up/tree/7093fd616df2f8ff72e73aab8de629ace20e82fe) |
| v4.4.1 | Dec 29, 2026 | Heal My Faith swapped in, fish at half speed | [`6f04b6a`](https://github.com/romellbermundo/raise-it-up/tree/6f04b6a0511f730adc026c05b9aa02843ca101fc) |
| v4.4.0 | Dec 29, 2026 | Jesus, Take the Wheel and Use This Gospel (Remix) | [`ecf01a3`](https://github.com/romellbermundo/raise-it-up/tree/ecf01a35dc03586ec7b40184066ac78acd919e7a) |
| v4.3.0 | Dec 29, 2026 | No-ad versions with backups | [`0dafd07`](https://github.com/romellbermundo/raise-it-up/tree/0dafd070fc02f754a70668a55291878c89b4f37e) |
| v4.2.0 | Dec 28, 2026 | Plays in the page only, outside app buttons removed | [`79977f2`](https://github.com/romellbermundo/raise-it-up/tree/79977f2464d0dca2345c5426c3f2af7d9ac3fe63) |
| v4.1.0 | Dec 28, 2026 | One-line title with the cross as the t | [`948c14e`](https://github.com/romellbermundo/raise-it-up/tree/948c14e773ee924f228ff527fc2f9960cdf36821) |
| v4.0.0 | Dec 28, 2026 | Deep water look with an upright cross | [`66e82c4`](https://github.com/romellbermundo/raise-it-up/tree/66e82c4411127221610ddf91d17707f75492fe39) |
| v3.0.1 | Dec 27, 2026 | Captions off, loading message | [`96588ec`](https://github.com/romellbermundo/raise-it-up/tree/96588ec2764fdbc4e485ffa5f7bc83f117a162af) |
| v3.0.0 | Dec 27, 2026 | Songs play in the page, one after another | [`6d72e30`](https://github.com/romellbermundo/raise-it-up/tree/6d72e303c79331178dd4116fde7456d3ccac12f9) |
| v2.0.0 | Dec 27, 2026 | Christian Jukebox: 60 songs, search, new README | [`43ba649`](https://github.com/romellbermundo/raise-it-up/tree/43ba6494fda7b4fcb4d6daabd4524fcb0b75055d) |
| v1.0.0 | Dec 27, 2026 | First jukebox, one song | [`5450f7f`](https://github.com/romellbermundo/raise-it-up/tree/5450f7fc232a0fe6fac6f5cd308d6e28439d0abf) |

To go back to one, open its link, copy `index.html` from there, and commit it to `main` as a new change. That way nothing in between is lost.

---

## 🏷️ Version History

### v4.5.2 — Back in the groove

- Took out Heal My Faith. Purpose stays.

### v4.5.1 — Purpose

- Swapped both Justin Bieber songs for Purpose.

### v4.5.0 — Justin Bieber

- Added Where You Go I Follow and Holy.

### v4.4.1 — Calmer water

- Swapped Use This Gospel (Remix) for Heal My Faith by Kid Rock feat. Eminem.
- The fish swim at half speed.

### v4.4.0 — Two more songs

- Added Jesus, Take the Wheel and Use This Gospel (Remix).

### v4.3.0 — Fewer ads

- Swapped 58 songs to versions that play without an ad, and kept backups where possible.

### v4.2.0 — Stay in the jukebox

- Removed the YouTube, Spotify and Apple Music buttons. Songs play right in the page.

### v4.1.0 — One line

- The title is on one line in a new font, with the cross as its "t". The fish now circle the whole name.

### v4.0.0 — Deep water

- New modern look: deep sea colours, a glowing arch and round player buttons.
- The spinning record is now a school of fish around a cross that always stays upright.

### v3.0.1 — Clear lyrics

- YouTube captions are switched off, so they don't cover the lyrics.
- A short message shows while a song loads or an ad runs.

### v3.0.0 — Press play

- Songs play inside the page, one after another, with Back, Play, Next and Shuffle.
- Added a share button.

### v2.0.0 — Christian Jukebox

- 60 songs: 20 from Romell's music folder and 40 more like them.
- Lyric videos first, chosen by view count.
- New name, a cross on the record, search and "Surprise me".

### v1.0.0 — First spin

- First jukebox, with one song: Holding On (Praise God) by Jon Reddick.
