---
title: MusicBrainz Metadata Provider
description: Features and Notes for the MusicBrainz Metadata Provider
---

# MusicBrainz Metadata Provider <img src="/assets/icons/musicbrainz-icon.svg" alt="MusicBrainz logo" style="width: 70px; float: right;"  loading="lazy" />

MusicBrainz is an open music encyclopedia that helps Music Assistant match the same artist, album, or track across your different music services. It's a built-in provider that's always enabled.

## Features

### Track genres

When Music Assistant links a library track to a MusicBrainz recording, it can fill in missing genres from that recording. This requires **Enable metadata retrieval from online metadata sources** in [Metadata settings](/settings/metadata-provider-settings/#metadata-settings). If the track already has genre tags or genre mappings, linking leaves them alone. Your genre exclusions still apply.

A track can have a MusicBrainz ID and still have no genre. Some recordings have no genres, and Music Assistant can identify tracks from an album without looking up each recording separately.

### Artist events

Music Assistant can show an **Artist Events** recommendation row with important dates: artist birthdays, memorials (death anniversaries), band founding dates, and disbanded dates. When enabled, this recommendation row appears on your Discover page.

<img width="2160" height="1188" alt="Artist Events recommendation showing timeline of events" src="/assets/screenshots/musicbrainz/timeline.png" loading="lazy" />

Events are grouped by type:

- **Birthdays** — Artists whose birthdays fall within the configured day window
- **In Memoriam** — Artists whose passing dates (death anniversaries) fall within the configured day window
- **Founded** — Bands/groups that were founded on dates within the window
- **Disbanded** — Bands/groups that disbanded on dates within the window

## Configuration

The provider has one configurable setting:

<img width="4512" height="1380" alt="Advanced configuration settings" src="/assets/screenshots/musicbrainz/config.png" loading="lazy" />

- **Number of days to scan** (default: 3, range: 1-15, only shown with **Show advanced settings** on) — How many days before and after today to include in the artist events recommendation row. For example, 3 days shows events from 3 days ago through 3 days ahead (7 days total window).

### Choosing a window

The default 3 days is a reasonable balance:

**Short windows (1–2 days):**
- More focused view, only showing immediate past and upcoming events
- Reduces clutter if you have a large library with many artists
- Good for daily check-ins

**Long windows (7–15 days):**
- Broader time range, more artist events visible
- Useful if you have a smaller library or prefer to see the full week/fortnight ahead
- May result in a long horizontal scroll if your library has many artists with events throughout the year
