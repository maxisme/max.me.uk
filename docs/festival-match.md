# Festival match — spec (draft)

> Connect your music, press one button, find out which festival was booked for you.

Status: draft for discussion. Nothing here is built yet. Open questions are at the end.

---

## 1. The idea in one paragraph

You connect your listening data. We already keep a database of the lineups of
roughly the 100 biggest festivals in the world, one row per artist per festival
per year. We score every festival against your taste and show your **#1
festival**, plus a runner-up and a wildcard. Each result comes with the acts you
would have seen, your best day to go, and a card you can share. The first
release is a look back: *"Your 2026 festival was…"*. It goes out in December,
while everyone is already sharing their year in music. As 2027 lineups come out,
the same page turns into *"Your 2027 festival is…"*.

## 2. Branding

| Name | Line | Notes |
| --- | --- | --- |
| **Booked** ⭐ | *"You've been booked: Primavera Sound 2026."* | Short, and works as a verb. My pick. |
| Wristband | *"The wristband you should have worn."* | Warm and physical, so it suits a past-tense result. |
| Headliner | *"Which festival was secretly booked for you?"* | Clear, but generic and hard to search for. |
| Festimate | *"Your festival, estimated."* | Clever pun, but clunky to say. |
| Main Character Stage | *"Every act on it is yours."* | Fun, but a mouthful. |

URL: `max.me.uk/booked/`. Result copy: *"Booked: **Primavera Sound 2026** —
14 of your artists, 9 of them on Saturday."*

Avoid anything that copies Spotify Wrapped's look or wording. A shareable
end-of-year card is fine. Copying their style is not.

## 3. The big constraint: Spotify won't let strangers log in

This decides the whole architecture, so it comes first.

Since the **February 2026** Spotify Web API changes, which reached existing apps
on 9 March 2026:

- An app in Development Mode can authorize **5 users** (existing apps keep any
  users they had over that number). The app owner must have **Premium**.
- To lift that cap you need **Extended Quota**. Since April 2025 that is only
  open to *organisations* with about 250k monthly active users. A personal site
  won't qualify.
- The current `/spotify` login hits this already: *"Ask Max to add your Spotify
  account to the app."*

So *"anyone presses a button on max.me.uk and connects Spotify"* **can't work
for the public.** Options, best first:

1. **Last.fm username: recommended as the public path.** It has no OAuth and no
   user cap. Type your username and we call `user.getTopArtists` with
   `period=12month` (or `overall`). It gives **real play counts**, which is
   better than anything Spotify exposes. Many Spotify users already scrobble to
   Last.fm.
2. **Spotify data export upload.** Users request *"Extended streaming history"*
   from Spotify and drop the JSON files on the page. It is processed **in the
   browser**, so nothing is uploaded. It has every play the user has ever made.
   The catch is that the export takes days to arrive, so it's a power-user path.
3. **Spotify login: for Max and the 4 allowlisted friends.** This reuses the
   existing app. Good for building and testing, and fine as the "private beta".
4. **Paste a playlist URL.** Mostly dead: since Feb 2026, `GET
   /playlists/{id}/items` only returns tracks for playlists the logged-in user
   owns or collaborates on.

All three working inputs end up as the same thing, a weighted artist list (§5).
That means the matching code doesn't care where the data came from.

## 4. Answering "most played, or only playlists?"

What the Spotify API still gives us after the Feb 2026 changes:

| Source | Endpoint | Scope | What it really is |
| --- | --- | --- | --- |
| Top artists | `GET /me/top/artists?time_range=…&limit=50` | `user-top-read` | Spotify's ranking of what you **play most**, for ~4 weeks, ~6 months or ~1 year. Ranked order only, no play counts. Top 50 per range. |
| Top tracks | `GET /me/top/tracks` | `user-top-read` | Same, for tracks. Its artists catch people who are missing from top artists. |
| Liked Songs | `GET /me/tracks` | `user-library-read` | What we already scrape. About 2,177 songs for Max. Shows what you *like*, not what you *play*, and goes back years. |
| Followed artists | `GET /me/following?type=artist` | `user-follow-read` | A strong, deliberate signal. Often sparse. |
| Recently played | `GET /me/player/recently-played` | `user-read-recently-played` | Last 50 plays only. Too thin to use. |

**So: yes, it can use most-played**, through top artists and top tracks, just
without real counts. My recommendation is to **combine top artists and likes**,
not choose one:

- Top artists say what you're into *now*. They're the best predictor of who
  you'd walk to a stage for.
- Likes give **depth and long-tail**. The small act on the bottom line of the
  poster that you liked three songs by is exactly what makes a match feel
  personal.
- Likes alone over-weight old taste. Top artists alone are capped at about 150
  artists and miss the long tail.

## 5. Matching

### 5.1 Your artist weights

For each artist `a`, add up:

```
top(a)    = Σ over ranges r ∈ {short:1, medium:2, long:3}:  r · (1 − rank/50)
likes(a)  = Σ over liked tracks by a:  0.5 ^ (age_in_years / 2)     # 2-year half-life
follow(a) = 1 if followed
w(a)      = 2·top(a) + log2(1 + likes(a)) + 0.5·follow(a)
```

A Last.fm user gets `w(a) = log2(1 + plays_12mo(a))`. A data export gets the
same, computed from the plays. Weight each listed artist on a track equally.

### 5.2 Festival score

```
billing(a, f) = 1.3 headliner · 1.0 main · 0.8 undercard      # from the poster
raw(f)        = Σ over a ∈ lineup(f) ∩ you:  w(a) · billing(a, f)
score(f)      = raw(f) / sqrt(|lineup(f)|)
```

The `sqrt` matters. Without it the festival with 400 acts (Glastonbury,
Coachella) wins for everyone just by having more chances to match. With full
normalisation (`/|lineup|`) a tiny festival with one artist you like would win.
The square root sits between the two. Tune it on Max's data plus the 4 beta
users.

### 5.3 What the result page shows

- **#1, plus runner-up and wildcard.** The wildcard is the best-scoring festival
  in a genre or continent unlike #1, because the surprise is part of the fun.
- **"Your lineup":** the matched acts on a mini poster, sized by your weight.
- **Best day:** if we have day splits, *"Go on Saturday: 9 of your 14."*
- **Near misses:** big artists of yours who played none of the top 100.
- **Share card:** an OG image at `/booked/r/<id>` that holds only the festival
  and artist names, nothing personal.

If nobody on any lineup matches (niche taste), fall back to Spotify artist
`genres` overlap. That field survived the Feb 2026 cuts, but it is often empty.
Last.fm tags (`artist.getTopTags`) are richer, so use those when the user came
in through Last.fm.

## 6. Festival database

### 6.1 Which festivals

Use a **hand-curated list, not a scraped ranking.** "Top 100 festival" rankings
are vague and mostly EDM (DJ Mag and the like). A curated list gives a
deliberate spread across genres and regions, which makes results more varied
and more interesting. Start with **about 60 for v1** and grow to 100.

Sketch: Glastonbury, Primavera Sound (Barcelona and Porto), Coachella,
Roskilde, Fuji Rock, Sziget, Lollapalooza (Chicago and the South American
ones), Tomorrowland, Sónar, Dekmantel, Pitchfork (Chicago, Paris and London),
Green Man, End of the Road, Latitude, Reading & Leeds, All Points East, Field
Day, Øya, Flow, Way Out West, Best Kept Secret, Rock Werchter, Pukkelpop, Mad
Cool, NOS Alive, Hellfest, Wacken, Download, Newport Folk, Bonnaroo, Outside
Lands, Governors Ball, Austin City Limits, Splendour in the Grass, Laneway,
Summer Sonic, Afropunk, Montreux Jazz, Boiler Room Festival, Awakenings…

The list lives in `data/festivals/festivals.toml` as slug, name, city, country,
lat/lng, dates, genres and the official URL.

### 6.2 Shape: data in git, not a database server

The data is small. Roughly 100 festivals × about 150 acts is **about 15k rows a
year**, which is a few hundred KB of JSON. That fits how this repo already
works (`data/tracks.json` is snapshotted through PRs):

```
data/festivals/festivals.toml             # the curated list
data/festivals/<slug>/<year>.json         # one lineup
data/artists.json                         # name → spotify id / mbid / lastfm name cache
```

```jsonc
// data/festivals/primavera-sound/2026.json
{
  "festival": "primavera-sound",
  "year": 2026,
  "dates": ["2026-06-04", "2026-06-06"],
  "source": "https://www.primaverasound.com/…",
  "scraped_at": "2026-05-01T…",
  "acts": [
    { "name": "Charli xcx", "spotify_id": "…", "billing": "headliner", "day": "2026-06-05" },
    { "name": "Haley Heynderickx", "spotify_id": "…", "billing": "undercard", "day": null }
  ]
}
```

`build.mjs` compiles all of this into one `dist/booked/lineups.json`: an index
from artist id to the festivals and billings they appear on. Each user
download is then about 200–400 KB gzipped, served once and cached.

**Why not D1/Postgres?** Nothing would query it except the build. Git also
gives free history, review and hand-correction. When a scraper gets something
wrong, the fix is a one-line PR edit. If the data ever outgrows this, moving it
to D1 is easy.

### 6.3 Getting the lineups (scraping)

Lineups are messy. They're often only a **poster image**, they change through
the year, and every site is different. Plan:

1. **Per-festival fetchers**, tried in order:
   - an official lineup page or JSON API (many festival sites are Next.js apps
     with the lineup embedded in `__NEXT_DATA__` or similar)
   - a poster image, read with an LLM vision call
   - **Wikipedia** for past years. Most big festivals have per-year lineup
     tables, which makes it the easiest source for the historical feature (§8).
   - Clashfinder has good, timetabled data for many festivals, but **ask
     permission** before using it. It's one person's project.
2. **LLM extraction** turns the HTML or image into the JSON above, using a
   structured-output schema. One call per festival per scrape is cheap.
3. **Artist resolution**: name → Spotify artist id, cached in
   `data/artists.json`:
   - Use `GET /search?type=artist`. Since Feb 2026 the max `limit` is **10**.
     That's fine, but one call per artist, and batch `GET /artists` is gone.
     Only new names are looked up, so it costs about 15k calls once, then a
     trickle.
   - Ambiguous names ("Air", "Low", "Yard Act" vs. a cover band): pick the
     candidate whose genres best fit the festival. Below a confidence
     threshold, mark `"needs_review": true` and list it in the PR body for a
     human to decide.
   - Also store the MusicBrainz id when available, so Last.fm and export users
     can match on more than a name string.
4. **Runs as a GitHub Action** (`.github/workflows/lineups.yml`), weekly from
   January to July while lineups are announced and monthly after that. It opens
   a PR only when a lineup changed, the same pattern as `tracks.yml`. The PR
   body lists added and removed acts and any `needs_review` names.

Rate limits and robots: one request per festival per run, a polite user agent
with no personal details, and respect `robots.txt`.

## 7. Architecture

Everything that touches a user's music happens **in their browser**:

```
max.me.uk/booked/
  ├─ pick input: [Spotify login] [Last.fm username] [drop data export]
  ├─ Spotify: Authorization Code + PKCE, done in the browser
  │    → no client secret, the token stays in the page, nothing is stored server-side
  ├─ fetch lineups.json (static, cached)
  ├─ compute weights + scores (§5) in JS
  └─ render result; "share" POSTs only {festival, matched artist names} → R2 → /booked/r/<id>
```

- **PKCE in the browser** instead of the current server-side `/spotify` flow.
  For Max's 2,177 likes that is 44 pages of `/me/tracks` plus 3 `/me/top`
  calls. That would blow through the Pages Function and Worker free-tier limits
  of 50 subrequests and 10 ms CPU. In the browser it's free and private.
  - The scope is `user-top-read user-library-read user-follow-read`, a superset
    of today's `user-library-read`.
  - Add the redirect URI `https://max.me.uk/booked/` to the existing Spotify
    app. It shares the 5-user allowlist.
- **Last.fm** needs an API key. The key isn't secret in the same way, but proxy
  it through a small Pages Function (`/api/lastfm/top-artists?user=`) so it
  isn't in page source and we can cache it.
- **Nothing personal is stored.** The only server write is an opt-in share card.

New or changed files (rough):

```
content/booked/_index.md          # the page
static/js/booked.js               # input adapters, scoring, render
static/css/…                      # poster styling
functions/api/lastfm/top-artists.js
functions/booked/r/[id].js        # share card page + OG image
scripts/lineups/                  # fetchers, LLM extraction, artist resolution
data/festivals/…, data/artists.json
.github/workflows/lineups.yml
build.mjs                         # + compile lineups.json
```

## 8. Later ideas

- **Your festival, every year.** Liked Songs has `added_at` going back years,
  and Wikipedia has past lineups. *"2019 you would've loved Primavera 2019;
  2023 you would've gone to Dekmantel."* It shows how your taste moved. Of
  everything here, this is the feature that most makes the site feel like Max's
  own.
- **Clash finder for you.** Where timetables exist, show your personal clashes:
  *"Bad news: two of your top 10 both on at 22:15 Saturday."*
- **2027 alerts.** *"Tell me when a lineup lands that beats your current #1"*.
  This needs a stored email and a refresh token, so it's opt-in and later.
- **Friends mode.** Two people's results combined: which festival should you go
  to *together*?
- **Travel.** Add flight price and distance from you to the result. That's a
  nice tiebreaker between #1 and the runner-up.

## 9. Phasing

1. **Data first**: the curated list, 2026 lineups for about 60 festivals,
   artist resolution, and `lineups.json` in the build. Checked against Max's
   `data/tracks.json` offline, so scoring can be tuned before any UI exists.
2. **Page + Spotify PKCE** (Max and beta users), then the share card. Launch as
   *"Your 2026 festival"* in December.
3. **Last.fm input**, which makes it public.
4. **Data-export input**, then 2027 lineups as they're announced.
5. **Historical** "every year" mode (§8).

## 10. Open questions

1. **Public or private?** If it has to work for strangers, Last.fm or the data
   export becomes the main input and Spotify becomes the beta path (§3). OK?
2. **Likes vs. most-played.** I recommend combining both (§4). Any reason to
   prefer likes only, given Max's library already has a history in git?
3. **How many festivals, and which?** Is 60 enough for v1? Should the list lean
   towards what Max would actually go to, or be "objectively" global?
4. **Which name:** Booked, Wristband, or something else?
5. **Look back or ahead?** Should v1 be *"2026, looking back"* (all lineups
   final, Wrapped-season timing), or wait for 2027 lineups?
6. **Clashfinder:** should we ask its maintainer about using their data? It
   would save a lot of scraping, and it has timetables.

---

Sources for the Spotify constraints: [Feb 2026 migration guide](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide),
[Feb 2026 developer access update](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security),
[July 2026 changelog](https://developer.spotify.com/documentation/web-api/references/changes/july-2026),
[Extended Access criteria (Apr 2025)](https://developer.spotify.com/blog/2025-04-15-updating-the-criteria-for-web-api-extended-access).
