# Karaoke Song Finder

A phone app that finds karaoke song numbers fast.

**Try it:** https://amyvdesign.github.io/karaoke-song-finder/

<p>
  <img src="docs/home.png" width="260" alt="Home screen with a search box, a Pick for me card, and a short list of crowd favorites">
  <img src="docs/search.png" width="260" alt="Search results for the words dont stop, with song numbers on each card">
  <img src="docs/best-picks.png" width="260" alt="Mixtapes tab with a row of cassette tapes and the Duets list as song cards">
</p>

## The short version

My local karaoke bar keeps its song list in paper binders. The list has more than 65,000 songs. It takes a long time to find one song, and a lot of people do not know what to sing.

I designed and built a phone app that searches the whole list in under a second. I built it in one afternoon with Claude as my build partner.

- **Role:** Product design, UX, direction of the AI build
- **Platform:** Mobile web app (installs to the Home Screen, works offline)
- **Status:** Built and tested in a phone-size browser. Not tested at the bar yet.

## The problem

At the bar, you write your song number on a slip of paper and hand it to the host. To get that number, you flip through binders.

Three things go wrong:

1. **It is slow.** The song book for this machine is 1,706 pages.
2. **People get stuck.** Many people do not know what they want to sing.
3. **People forget titles.** Sometimes you only know a few words of the song.

## What I built

**Search.** Type part of a title or an artist. The song number shows under each result. Tap an artist to see all of their songs.

**Best picks.** Eleven lists for people who do not know what to sing: crowd favorites, easy to sing, duets, big voice, 80s, 90s, 2000s to now, country, rock, hip-hop and R&B, and Spanish. Every pick is checked against the list, so every pick is on the machine.

**My list.** Tap the star to save a song. The list stays on your phone, so you can line up songs before your turn.

**Check the song.** Each song has a Listen link (YouTube Music) and a Lyrics link (Google), so you can make sure it is the right one.

**A few words only.** The Lyrics chip takes the words you remember and opens a search for the song title.

## Design decisions

**Phone first.** People use this standing at a bar with one hand. The tabs sit at the bottom where the thumb reaches. The search box stays at the top while you scroll. Tap targets and spacing follow Apple and Material sizes.

**The number is the hero.** The whole point is to copy a number onto paper. The number is the largest text in each row. I first split long numbers into two groups to make them easier to read. Then I took the space out. People copy the number onto a paper slip, and it has to match the machine exactly.

**One song, many numbers.** About 9,000 songs are on the machine more than once. One song has five numbers. Showing all of them was noise. Now each song shows the newest number of each kind, and the rest sit behind an "older" link.

**Honest labels.** The numbers come in two kinds. The 6-digit numbers look like the music video versions. The 8-digit numbers look like standard karaoke tracks. I labeled them "Video" and "Standard". My first label for the second kind was "Karaoke", but both kinds are karaoke, so that label was wrong. The app also says that these labels are not confirmed on the machine yet.

**Dark, because bars are dark.** The first version was light and looked like a document. I looked at other karaoke and music apps. Most of them are dark, with bold color tiles and a clear home screen. The app now has a dark theme and a "Pick a song for me" card for people who are stuck.

**Fun, then calm.** My first fun version had eleven bright cassettes, a glass card, and color on every control. It was too busy. I kept the idea and cut the noise: one row of tapes, color only on the tape label, and grey controls.

**Tabs that connect.** An early home screen showed the tapes on the Search tab, but tapping one jumped to another tab. That felt broken. Now the tapes live in the Mixtapes tab, where they pick the list. The home screen shows a few crowd favorites with a "See all mixtapes" button, so the path between tabs is clear. Help moved to a small "?" button.

**Mixtapes.** Each Best picks list is a cassette tape. The tapes sit in one row that you swipe, and the reels spin when you press one. A mixtape is a hand-picked list of songs, so the picture explains the feature. My portfolio site has a folder that opens when you scroll, and I wanted the same kind of playful object here.

**Color with a job.** The app uses my brand colors. Each Best picks category has its own color, and the song numbers change color with it. You always know which list you are in.

**Numbers are data. Buttons are actions.** In one version the numbers and the buttons were both tinted pills, so they looked the same. Now numbers are plain large text, and only the things you can tap look like buttons.

## How I worked with AI

I directed the build in plain language and reviewed every screen. Claude wrote the code and handled the data.

What the AI did well:

- Read the 1,706-page PDF and turned it into clean data: 75,034 rows became 65,963 songs after duplicate versions were merged.
- Found and fixed data errors. The source spreadsheet had turned some titles into numbers. Example: the song "7/11" was listed as "45484".
- Matched a list of well-known karaoke songs against the data to build the Best picks.

What needed my eye:

- Spacing. The first builds had gaps that were off, and one gap was missing because of a style bug. I caught these in review.
- Labels and wording that would confuse a real person at the bar.
- What to show and what to hide.

## What is not done

- I have not tested the numbers on the machine at the bar.
- "Video" and "Standard" are a best reading of the list. They need one test to confirm.
- "Newest" means the highest number. The list has no dates.
- The Spanish picks list is short, because most Spanish hits I looked for are not in this library.

## Tech

- One HTML file, plain CSS and JavaScript, no framework
- `songs.json` holds the song data (title, artist, numbers)
- A service worker and a web app manifest make it installable and usable offline
- Hosted on GitHub Pages

## Put it on your phone

1. Open the link above in Safari (iPhone) or Chrome (Android).
2. iPhone: tap Share, then "Add to Home Screen". Android: tap the menu, then "Add to Home screen".

## Notes

This is a personal project. It is not an official product of the bar or of Acesonic. The song list is for the Acesonic KOD-6888 English and Spanish library, dated October 2024.

Design and direction by Amy Vorchheimer. [amyvdesign.com](https://amyvdesign.com)
