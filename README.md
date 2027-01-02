# 🎶 Christian Jukebox

[![Raise It Up worship stage](./.github/readme/banner.webp)](./.github/readme/banner-full.webp)

<div align="center">

**PICK A SONG. RAISE IT UP!**

*Sixty-two contemporary Christian and gospel songs, one after another.*

*For the kitchen, the drive and the quiet moments in between.*

[🌐 Open Christian Jukebox](https://romellbermundo.github.io/raise-it-up/) · [📦 Source Code](https://github.com/romellbermundo/raise-it-up)

</div>

---

## 📑 Table of Contents

- [About Christian Jukebox](#-about-christian-jukebox)
- [How It Works](#-how-it-works)
- [Key Features](#-key-features)
- [Song List](#-song-list)
- [Song Not in the Playlist?](#-song-not-in-the-playlist)
- [Getting Started](#-getting-started)
- [Publishing on GitHub Pages](#-publishing-on-github-pages)
- [Project Structure](#-project-structure)
- [Technology](#-technology)
- [Under the Hood](#-under-the-hood)
- [Design Philosophy](#-design-philosophy)
- [Privacy and Limitations](#-privacy-and-limitations)
- [Credits](#-credits)
- [Checkpoints](#-checkpoints)
- [Version History](#-version-history)

---

## 📖 About Christian Jukebox

**Imagine a jukebox that only plays songs of faith.** You press Play once and the praise carries on.

It started with the Christian Music folder on Romell's phone. There are 22 of his own picks, and 40 more chosen to go with them. Most play as lyric videos, so the music starts without a long intro and everyone can sing along.

It is one web page. Visitors don't install anything, create an account or sign in.

---

## 🔄 How It Works

```text
        OPEN THE PAGE
              │
              ▼
         PRESS PLAY  ◄───────────┐
              │                  │
              ▼                  │
        SONG FINISHES            │
              │                  │
              ▼                  │
       NEXT SONG LOADS ──────────┘
              │
              ▼  video not working?
      TRY THE BACKUP VIDEO
              │
              ▼  still not working?
      SKIP TO THE NEXT SONG
```

---

## ✨ Key Features

### ▶️ Nonstop Play

When one song ends, the next begins. After the last one, the list starts over.

### 🔀 Shuffle

Mix the order and start fresh.

### 👆 Your Choice, Anytime

Use **Back** and **Next**, or tap any title to play it.

### 🔎 Search

Find a song by title or artist.

### 📝 Lyric Videos First

60 of the 62 songs use a lyric video.

### 🔇 Almost No Ads

60 of the 62 songs use a version that played without an ad when it was picked. The two exceptions are "Goodness of God" and "Your Way's Better".

### 🛟 Backup Videos

Most songs have a second version ready. If the first one stops working, the jukebox switches to it, and only then moves on.

### 🐟 Deep Water Design

The "t" in the title is a gold cross, and a school of glowing fish circles the name. They swim faster while a song plays.

### 📱 Made for Phones

Large buttons and a compact layout. On tall screens the video stays in view while you browse.

### 🔗 Share with Your Friends

One tap shares the link or copies it.

---

## 🎵 Song List

**62 songs:** 22 under "Your songs" and 40 under "More like these".

<details>
<summary><b>Show the full playlist</b></summary>

<br>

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

</details>

---

## 🎤 Song Not in the Playlist?

This is how a new song gets captured and added.

```text
   HEAR A SONG YOU LIKE
            │
            ▼
   CAPTURE TITLE + ARTIST
            │
            ▼
   ALREADY IN THE LIST? ── yes ──► JUST PLAY IT
            │ no
            ▼
   FIND THE RIGHT VIDEO
            │
            ▼
   ADD ONE LINE TO songs
            │
            ▼
   TEST, UPDATE, COMMIT
```

### 1. Capture it

Save the **title** and the **artist**. Any of these works:

- A screenshot of your music player or folder.
- The YouTube link.
- The song name and who sings it, typed or spoken.

The artist matters. This list already has two different songs called "Gratitude".

### 2. Check the list

Search the jukebox first, by title and then by artist, in case it's already there.

### 3. Find the right video

Search YouTube for the artist, the title and the word `lyrics`. Choose a video that passes these checks:

| Check | What to look for |
|---|---|
| Right song | Same artist and version. Not a cover, karaoke, sped-up, slowed or AI copy |
| Lyrics | A lyric video first, then official audio, then the music video |
| No long intro | About the same length as the song itself |
| No ads | It starts without an ad. Play it more than once, because ads vary |
| Views | If several pass, take the one with the most views |
| Plays on other sites | See the test below |

To test that last one, put the video ID at the end of this address and open it:

```text
https://www.youtube.com/oembed?format=json&url=https://www.youtube.com/watch?v=VIDEO_ID
```

If you see the video's details, it should play in the jukebox. If you see an error such as "Unauthorized", pick another video.

Then choose a **backup**: a popular version of the same song, even if it has ads.

### 4. Add it

The video ID is the 11 characters after `v=` in a YouTube link, or after `youtu.be/` in a short one. Add a line to `songs` in `index.html`:

```js
{title:"Song title",artist:"Artist",yt:"VIDEO_ID",alt:"BACKUP_ID"},
{title:"Song title",artist:"Artist",yt:"VIDEO_ID",alt:"BACKUP_ID",pick:1},
```

- `yt` is the video that plays. `alt` is the backup, and you can leave it out.
- Without `pick:1`, the song goes under "Your songs". Keep those lines together at the top of the list.
- With `pick:1`, it goes under "More like these".

### 5. Test it

Run the page locally ([Option B](#-getting-started)), tap the song, and listen. Check that it's the right song, that it has sound, and that it fits with the songs around it.

### 6. Save it

Update the song list and the song counts in this README, add a line to the [Version History](#-version-history), then commit the change on its own so it becomes a checkpoint.

---

## 🚀 Getting Started

### Option A — Use the live website

Visit **[Christian Jukebox](https://romellbermundo.github.io/raise-it-up/)** and press Play.

### Option B — Run locally

With Python 3 installed:

```bash
git clone https://github.com/romellbermundo/raise-it-up.git
cd raise-it-up
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). If you double-click `index.html` instead, the button opens the live site, because YouTube's player expects a web address.

---

## 🌐 Publishing on GitHub Pages

There is nothing to build.

1. Make the repository **Public** (needed for Pages on the free GitHub plan).
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Pick **main** and **/ (root)**, then **Save**.

After that, pushes to `main` update the site within a few minutes.

---

## 🏗️ Project Structure

```text
raise-it-up/
├── .github/
│   └── readme/
│       ├── banner.webp
│       └── banner-full.webp
├── index.html        ← the whole app
└── README.md
```

---

## 🛠️ Technology

| Layer | Technology |
|---|---|
| Interface | HTML, CSS, plain JavaScript |
| Music and video | [YouTube IFrame Player API](https://developers.google.com/youtube/iframe_api_reference) |
| Fish animation | HTML canvas, drawn in code |
| Fonts | Righteous and Figtree, from Google Fonts |
| Hosting | GitHub Pages |
| Version control | Git and GitHub |

---

## 🔬 Under the Hood

| Piece | Job |
|---|---|
| `songs` | The list: title, artist, YouTube video ID and backup |
| `order` | The play order, as positions in `songs` |
| `cur` | The song in the window |
| `show(i)` | Puts a song in the window |
| `pick(i)` | Shows a song and plays it |
| `step(n)` | Moves forward or back in `order`, wrapping around both ends |
| `onStateChange` | Calls `step(1)` when a video ends |
| `onError` | Tries the backup, then skips, and stops after every song has failed |
| `sea` | The fish: `sea.on` while playing, `sea.boost` when a song is picked |
| `filter()` | Hides the songs that don't match the search |

**The key idea:** Shuffle rearranges `order`, not `songs`. The list on screen stays put while the play order changes. It uses a Fisher-Yates shuffle, which gives every order an equal chance.

Where YouTube's player can't load, the page shows a button that opens the live site at the chosen song.

---

## 🎨 Design Philosophy

**Modern, but reverent.**

- **The cross stays upright:** it stands still as the "t" in the name while everything else moves around it.
- **Fish in deep water:** the fish is one of the oldest Christian symbols. Their feel was inspired by the opening of *The Chosen*, with original artwork.
- **Stay in the music:** songs play right on the page, with no buttons leading to other apps.
- **Easy to read:** deep sea colours, gold and coral, with big titles.

*Press Play, and let the songs do the rest.*

---

## 🔒 Privacy and Limitations

- The page asks for no sign-in and saves nothing. The embedded YouTube player follows YouTube's own privacy terms. Fonts load from Google Fonts.
- YouTube decides when ads appear, so a song without ads today may have one later.
- An internet connection is required.
- Videos can be removed or blocked by their owners or by region.
- Phones may pause playback when the screen locks or you switch apps.

---

## 🙏 Credits

Songs and videos belong to their artists, composers and publishers. This page only plays them through YouTube.

**Project:** Romell Bermundo, built with help from Claude.

---

## 🚩 Checkpoints

<details>
<summary><b>Open the project as it was at an earlier version</b></summary>

<br>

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

</details>

---

## 🏷️ Version History

### v4.5.3 — A new README

- Rebuilt the README in the NEXUS 01 style, to match Pasko Jukebox.
- Added the steps for capturing a song that isn't in the playlist.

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

<details>
<summary><b>Earlier versions</b></summary>

<br>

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

</details>

<div align="center">

**Praise God! 🎶**

</div>
