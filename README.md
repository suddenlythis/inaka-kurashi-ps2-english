# Inaka Kurashi - Minami no Shima no Monogatari (PS2) English translation v1.0

An unofficial fan translation patch for **Inaka Kurashi: Life on a Southern Island** (Inaka Kurashi - Minami no Shima no Monogatari / いなか暮らし 南の島の物語).
It contains only the changes to the game's files, not the game. You need your own copy of
**Inaka Kurashi - Minami no Shima no Monogatari (Japan)** (SLPS-20222), the Redump version.

Inaka Kurashi is an adventure game from Polygon Magic, published by Victor Interactive Software in Japan in 2002 for the PlayStation 2. Tomoko, a worn-out Tokyo teenager, spends two weeks on a small island near Okinawa with grandparents she has never met. The game is her fourteen days there, with diving, the sanshin, the Star Festival and the people of the island. This release has the full game in English.

March 22. Tomoko is fifteen, has just passed her high-school entrance exams, and is drained. Her mother Sachie, who left the island as a girl, sends her to Kugaki Island for her grandmother's birthday. Tomoko has never met her grandparents. She steps off the boat polite and listless, and the island takes it from there.

**[Download the patch (v1.0)](https://github.com/suddenlythis/inaka-kurashi-ps2-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the logo redrawn in English and the English credit above the copyright line.">
</p>

## Progress

Version 1.0: the whole game in English, from the opening phone call to the epilogue letters and the credits, with the menus, the island map and every picture with text.

| Area | Status | Details |
|---|---|---|
| English text system | Done | Every subtitle in the game is a picture. All 2,372 were redrawn in English, in a font that fits two or three lines of up to 44 letters |
| Story | Done | Every scene, from the phone call to the farewell and the three epilogue letters, and the short chats around the island |
| Added subtitles | Done | 42 spoken lines that the Japanese game leaves without text now have subtitles |
| Menus and system text | Done | Title menu, settings, calendar, island map and place names, pass time, save and load, key items and the recipe |
| Pictures with text | Done | The title logo, the day cards, the diving and sanshin screens, the captions for found things, the Yes and No answers |
| Credits | Done | The staff roll in English, with the names romanised |
| Tested on | PCSX2 | |

## About the game

| | |
|---|---|
| Released | 12 September 2002, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | Victor Interactive Software |
| Developer | Polygon Magic |
| Platform | PS2 |
| Product code | SLPS-20222 |

It was never released outside Japan.

March 22. Tomoko is fifteen, has just passed her high-school entrance exams, and is drained. Her mother Sachie, who left the island as a girl, sends her to Kugaki Island for her grandmother's birthday. Tomoko has never met her grandparents. She steps off the boat polite and listless, and the island takes it from there.

## Screenshots

| | |
|---|---|
| ![The opening phone call. Oba hears that Tomoko is coming to the island.](screenshots/02_phone_call.png) | ![Tomoko meets her grandparents at the harbour.](screenshots/03_arrival.png) |
| ![The day card for March 23, the first morning on the island.](screenshots/04_day_card.png) | ![Haisai, Tomoko! Breakfast with Oji and Oba.](screenshots/05_first_morning.png) |
| ![The Square button menu: Calendar, Map and Pass Time.](screenshots/06_time_menu.png) | ![The calendar, with the day and the time of day.](screenshots/07_calendar.png) |
| ![The island map, with Kugaki Village and the Maezato house.](screenshots/08_island_map.png) | ![The settings screen.](screenshots/09_settings.png) |
| ![The Load Data screen.](screenshots/10_load_data.png) | ![Oji shows Tomoko the sanshin.](screenshots/11_sanshin_talk.png) |
| ![The sanshin minigame, with its help in English.](screenshots/12_sanshin.png) | ![Diving on the reef.](screenshots/13_diving.png) |
| ![The staff credits, with the cast in English.](screenshots/14_credits.png) |   |

## How to patch

Short version: patch your `Inaka Kurashi - Minami no Shima no Monogatari (Japan).bin` with the `.xdelta` file and open the result
in a PlayStation 2 emulator such as PCSX2, or a console that runs disc images. Put Inaka Kurashi - Minami no Shima no Monogatari (English).cue from the zip next to the patched file and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- Island speech is plain, warm English. There is no invented accent.
- Okinawan words such as Haisai, Oji (grandfather) and Oba (grandmother) are kept where the islanders use them, and the scene makes them clear.
- Tomoko says Grandma and Grandpa until she asks about the island words and switches to Oba and Oji, as in the Japanese.
- Names are given name first, such as Taisuke Takara and Izumi Higa.
- 42 spoken lines have no subtitle in the Japanese game, mainly the farewell and the three epilogue letters. English subtitles were added for them, so nothing said is missed.
- Staff names in the credits are romanised from the kanji.

## What is in English

- All 2,372 subtitles, redrawn in English.
- 42 new subtitles for spoken lines that had none, mainly the farewell and the three epilogue letters.
- The title logo and the title menu.
- Settings, the calendar, the island map and place plates, pass time and the day cards.
- Key items, the recipe pages, the diving and sanshin minigame screens, save and load.
- The captions for found things, the Yes and No answers and the memory card title.
- The staff credits.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Every subtitle is a picture in the game's data. All 2,372 subtitle pictures were redrawn in English at the same size, so the game's own timing and lip sync are unchanged.
- 42 subtitles were added to the event scripts for spoken lines that the Japanese game leaves without text.
- The menu, map, minigame and credit pictures were redrawn in English in the style of the original.
- The title logo was redrawn in English as Inaka Kurashi, Life on a Southern Island.
- The title screen has the English credit above the copyright line.
- The save on the memory card is titled Inaka Kurashi.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the subtitles.
- Shop and inn signs, a hanging scroll and the boat's name, which are part of the scenery.
- The shaman's chant at the festival, which has no subtitle in the original either.
- The ending song, Nada Sousou.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English, with 42 subtitles added for spoken lines that had none. |

---

This is an unofficial, non-commercial fan work. Inaka Kurashi and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
