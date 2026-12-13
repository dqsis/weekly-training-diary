# weekly-training-diary

A week of workouts, as Markdown, ready to paste into a weekly review.

My Garmin watch records the workouts. [intervals.icu](https://intervals.icu) (free) receives them through its official Garmin sync. `training` reads them back with a personal API key and prints one compact block: a table of the week's sessions and a one-line summary. One Python file, standard library only, no Garmin password anywhere.

```
$ training
### Training 2026-W50 (07 Dec – 13 Dec)

| Day | Type | Workout | Time | Distance | Avg HR | Load |
|---|---|---|---|---|---|---|
| Tue 08 | Run | Easy run | 0:52 | 8.2 km | 138 | 52 |
| Thu 10 | Weight Training | Strength | 0:45 | – | 112 | 30 |
| Sun 13 | Hike | Forest loop | 1:40 | 7.9 km | 121 | 48 |

**Week:** 3 sessions, 3:17 h, 16.1 km, load 130. Hike 1× (1:40), Run 1× (0:52), Weight Training 1× (0:45).
```

*(Sample data.)*

## Usage

    training              this ISO week (Mon–Sun)
    training last         last week
    training 2026-W50     a given ISO week
    training ... --raw    the API's raw JSON for that week

Load is intervals.icu's training load for the session (from heart rate when there is no power or pace).

## Setup

1. Create a free account at intervals.icu and connect Garmin under **Settings → Connections**.
2. Under **Settings → Developer Settings**, generate an API key and note your athlete ID (`i` followed by digits).
3. Store both outside the repo:

   ```
   mkdir -p ~/.config/intervals && chmod 700 ~/.config/intervals
   printf 'INTERVALS_ATHLETE_ID=i123456\nINTERVALS_API_KEY=your-key\n' > ~/.config/intervals/credentials
   chmod 600 ~/.config/intervals/credentials
   ```

   `training` refuses to run if the file is readable by anyone else.
4. Put it on your PATH: `ln -s "$PWD/training" ~/.local/bin/training`.

Needs Python 3.9 or newer. Nothing to install.

## Notes

- **Why not read Garmin directly?** Garmin has no API for personal use. The unofficial libraries log in as you, need your password, and broke when Garmin changed its login in March 2026. intervals.icu is an official Garmin partner, and its API key just works.
- **Why not Strava?** Its API is now tied to a paid subscription, and its terms are strict about AI tools.
- **Cloudflare:** intervals.icu sits behind Cloudflare, which blocks Python's default User-Agent with a 403. `training` sends its own.
- **History:** when you first connect, Garmin sends older workouts in its own time (hours to days, at most a year back). Don't reconnect to hurry it: Garmin rejects repeat requests.
