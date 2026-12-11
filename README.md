# training-data

`training` prints a week of workouts from [intervals.icu](https://intervals.icu) as Markdown, ready to paste into a weekly review. Garmin syncs to intervals.icu; this reads the workouts back with a personal API key. One Python file, standard library only.

    training              this ISO week (Mon–Sun)
    training last         last week
    training 2026-W50     a given ISO week
    training ... --raw    the API's raw JSON for that week

Credentials live outside the repo in `~/.config/intervals/credentials` (chmod 600):

    INTERVALS_ATHLETE_ID=i123456
    INTERVALS_API_KEY=...

Install: `ln -s ~/code/training-data/training ~/.local/bin/training`.
