# 🎶 Christian Jukebox

<div align="center">

**PICK A SONG. RAISE IT UP!**

*Contemporary Christian and gospel favourites in one jukebox.*

[📦 Source Code](https://github.com/romellbermundo/raise-it-up)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [How It Works](#-how-it-works)
- [Features](#-features)
- [Song List](#-song-list)
- [Getting Started](#-getting-started)
- [Under the Hood](#-under-the-hood)
- [Make It Yours](#-make-it-yours)
- [Privacy and Limitations](#-privacy-and-limitations)
- [Credits](#-credits)
- [Version History](#-version-history)

---

## 📖 About

**Christian Jukebox** is a small web page with 60 songs: 20 from Romell's own music folder and 40 more in the same style. Pick a title and open it on YouTube, usually as a lyric video, so the music starts without a long intro.

---

## 🔄 How It Works

```text
OPEN THE PAGE
      │
      ▼
 PICK A SONG  ◄──────────┐
      │                  │
      ▼                  │
 RECORD SPINS            │
      │                  │
      ▼                  │
 PLAY ON YOUTUBE         │
      │                  │
      ▼                  │
 COME BACK FOR MORE ─────┘
```

---

## ✨ Features

- **▶ Play on YouTube:** one tap opens the chosen video.
- **📝 Lyric videos first:** 54 of the 60 songs open a lyric video.
- **🎧 Other apps:** buttons to find the same song on Spotify or Apple Music.
- **🔎 Search:** find a song by title or artist.
- **🎲 Surprise me:** picks a random song.
- **🎵 Two lists:** "Your songs" and "More like these".
- **📱 Made for phones:** large buttons and a single-column layout on small screens.

---

## 🎵 Song List

### Your songs

| Code | Song | Artist |
|---|---|---|
| A1 | That's Who I Praise | Brandon Lake |
| A2 | I'm So Blessed | CAIN |
| A3 | Yes He Can | CAIN |
| A4 | Build a Boat | Colton Dixon |
| A5 | For My Good ♪ | AFTR |
| A6 | Gratitude ♪ | AFTR |
| B1 | Holding On (Praise God) | Jon Reddick |
| B2 | No Fear | Jon Reddick, We The Kingdom |
| B3 | Overcomer | Mandisa |
| B4 | Stronger | Mandisa |
| B5 | Perfect ♪ | AFTR |
| B6 | God Is Good | Phil Wickham |
| C1 | What an Awesome God | Phil Wickham |
| C2 | Holy One | Sophia Olisa |
| C3 | Fill Me Up | Tasha Cobbs Leonard |
| C4 | Revelation | Third Day |
| C5 | Soul on Fire | Third Day |
| C6 | This Is Jesus ♪ | Jordan Smith |
| D1 | You Get the Glory ♪ | JJ Hairston feat. Timothy Reddick |
| D2 | Old Church Choir | Zach Williams |

### More like these

| Code | Song | Artist |
|---|---|---|
| D3 | Gratitude | Brandon Lake |
| D4 | Hard Fought Hallelujah | Brandon Lake |
| D5 | Count 'Em | Brandon Lake |
| D6 | Rise Up (Lazarus) | CAIN |
| E1 | The Commission | CAIN |
| E2 | Miracles | Colton Dixon |
| E3 | God, Turn It Around | Jon Reddick |
| E4 | I Believe It (The Life of Jesus) | Jon Reddick |
| E5 | Good Morning | Mandisa feat. TobyMac |
| E6 | Bleed the Same | Mandisa feat. TobyMac, Kirk Franklin |
| F1 | Battle Belongs | Phil Wickham |
| F2 | House of the Lord | Phil Wickham |
| F3 | This Is Our God | Phil Wickham |
| F4 | Break Every Chain | Tasha Cobbs Leonard |
| F5 | You Know My Name | Tasha Cobbs Leonard feat. Jimi Cravity |
| F6 | Cry Out to Jesus | Third Day |
| G1 | Call My Name ♪ | Third Day |
| G2 | Chain Breaker | Zach Williams |
| G3 | Fear Is a Liar | Zach Williams |
| G4 | There Was Jesus | Zach Williams, Dolly Parton |
| G5 | Less Like Me | Zach Williams |
| G6 | Goodness of God | CeCe Winans |
| H1 | That's My King | CeCe Winans |
| H2 | Believe for It | CeCe Winans |
| H3 | My Jesus | Anne Wilson |
| H4 | Good God Almighty | Crowder |
| H5 | Grave Robber | Crowder |
| H6 | Joy in the Morning | Tauren Wells |
| J1 | Hills and Valleys | Tauren Wells |
| J2 | Help Is on the Way (Maybe Midnight) | TobyMac |
| J3 | The Goodness | TobyMac, Blessing Offor |
| J4 | Brighter Days | Blessing Offor |
| J5 | Jireh | Elevation Worship, Maverick City Music |
| J6 | Praise | Elevation Worship |
| K1 | Won't He Do It | Koryn Hawthorne |
| K2 | Love Theory | Kirk Franklin |
| K3 | I Smile | Kirk Franklin |
| K4 | Holy Water | We The Kingdom |
| K5 | The River | Jordan Feliz |
| K6 | Your Way's Better | Forrest Frank |

♪ = not a lyric video. These open an official audio, a music video or another upload.

---

## 🚀 Getting Started

No install, build step or account is needed. Download the repository and open `index.html` in a browser, or clone it:

```bash
git clone https://github.com/romellbermundo/raise-it-up.git
cd raise-it-up
```

---

## 🔬 Under the Hood

The code lives in `index.html`: HTML, CSS and plain JavaScript.

| Piece | Job |
|---|---|
| `songs` | The list: title, artist, YouTube video ID |
| `code(i)` | Turns a position into a jukebox code, such as A1 |
| `show(i)` | Puts a song in the window and builds its links |
| `pick(i)` | Shows the song and spins the record |
| `filter()` | Hides the songs that don't match the search |

---

## 🎨 Make It Yours

Add a line to `songs` in `index.html`:

```js
{title:"Song title",artist:"Artist",yt:"VIDEO_ID",pick:1},
```

- The video ID is the part after `v=` in a YouTube link. Without `yt`, the button opens a YouTube search instead.
- `pick:1` puts the song under "More like these". Leave it out for "Your songs", and keep those lines at the top of the list.

---

## 🔒 Privacy and Limitations

- The page asks for no sign-in and stores no personal data. Fonts load from Google Fonts.
- Songs open in YouTube, Spotify or Apple Music. They don't play inside the page, and there is no autoplay to the next song.
- An internet connection is required to play songs.
- Videos can be removed or blocked by their owners or by region.

---

## 🙏 Credits

Songs and videos belong to their artists, composers and publishers. This page only links to them.

**Project:** Romell Bermundo, built with help from Claude.

---

## 🏷️ Version History

### v2.0.0 — Christian Jukebox

- 60 songs: 20 from Romell's music folder and 40 more like them.
- Lyric videos first, chosen by view count.
- New name, a cross on the record, search and "Surprise me".

### v1.0.0 — First spin

- First jukebox, with one song: Holding On (Praise God) by Jon Reddick.
