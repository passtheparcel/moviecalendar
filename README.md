# Theatrical Release Calendar

Rolling US theatrical release calendar, cross-checked across
(window currently Nov 25, 2026–Jun 30, 2027; Thanksgiving week added Nov 23,
2026, April added Nov 24, 2026, and May–June 2027 added Dec 18, 2026 at
the user's request — the file name still says 2026-12, but
the rows start Nov 25):
- The Numbers release schedule (base: distributor + Wide / Limited)
- FirstShowing.net release schedules (curated cross-check)
- IMDb US calendar (for IMDb IDs)

Scope: wide-only, plus notable limited from major / mini-major distributors
(A24, Neon, Searchlight, Focus, Sony Pictures Classics, Bleecker Street,
IFC, Black Bear, Briarcliff, Lionsgate, MUBI, GKIDS, Netflix, Roadside, etc).
Wide expansions are ignored for now. Re-releases are excluded for now —
see `re-releases-excluded-for-now.csv`.

`MajorDistributor` is Y for studio and major mini-major distributors
(Disney, Warner Bros., Universal, Paramount, Sony, 20th Century, Amazon MGM,
Lionsgate, A24, Neon, Searchlight, Focus, Sony Pictures Classics, Bleecker
Street, IFC, Black Bear, Briarcliff, MUBI, GKIDS, Netflix, Roadside, Angel
Studios) and N for smaller / niche distributors (e.g. Vertical Entertainment,
Magenta Light Studios, Cineverse, Ketchup, Viva Pictures, Prathyangira).

For any title where sources disagree, the date in this file is the
adjudicated date, with the reasoning in the Notes column.

`TicketsOnSale` is a YYYY-MM-DD date when a ticket-sale date is known for
a title (from the user's Patreon ticket-sale emails, matched by title),
blank otherwise. Known so far: Jumanji: Open World Nov 30, 2026; The Angry
Birds Movie 3 Dec 3, 2026; Mr. Irrelevant Dec 8, 2026; The Beekeeper 2
Dec 18, 2026.

`PreviewDate` is the day before `ReleaseDate` (YYYY-MM-DD) for every row —
previews typically run the evening before a release. It is derived from the
release date, not sourced per film, so a film with earlier fan previews or
a different preview pattern may differ.

`TrackDates` is a comma-delimited list of YYYY-MM-DD dates to track for a
title. For a Friday release it is Thursday (preview) + Friday (release),
e.g. "2026-12-24, 2026-12-25". For a non-Friday release it is left blank
until the user decides what dates to track — those titles are flagged in
Notes as "Non-Friday release - tracking dates to be decided".

Box office (added Dec 6, 2026): `OpeningWeekend3Day` is the domestic
Fri–Sun 3-day gross in dollars (plain integer, no $ or commas), from Box
Office Mojo / The Numbers finals where available, estimates while the
weekend is still being reported. `OpeningScreens` is the opening theater
count. `InternationalThroughWeekend` is the total international gross
through that opening weekend in dollars (0 where there was no international
release yet, blank where no figure was reported). For Wednesday/Thursday
openings the 3-day is still Fri–Sun, and the longer opening frame is noted
in Notes — e.g. a 5-day Wed–Sun total for a Wednesday release, or a 4-day
Thu–Sun total for a Thursday release.

One-week hold: a title stays in the file for a week after its release so
its opening weekend can be recorded, then drops off on the first Monday
refresh where its ReleaseDate is more than 7 days old.

## Files

- `master-calendar-2026-12-2027-03.csv` — the master list, sorted by date
- `master-calendar-2026-12-2027-03.json` — same data as JSON, with metadata
- `re-releases-excluded-for-now.csv` — re-releases held out for now

## Pull it

CSV:
```
https://raw.githubusercontent.com/passtheparcel/moviecalendar/main/master-calendar-2026-12-2027-03.csv
```

JSON:
```
https://raw.githubusercontent.com/passtheparcel/moviecalendar/main/master-calendar-2026-12-2027-03.json
```

No auth needed — the repo is public.

## Refresh

Refreshed weekly (planned). Each refresh updates the CSV + JSON in place,
so the URLs above always return the latest version.
