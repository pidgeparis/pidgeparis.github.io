# PIDGE — the Paris pigeon

The website of Pidge, for [@pidgeparis](https://www.instagram.com/pidgeparis/). The community feeds him. The community makes him grow.

All the numbers come from one file: `data.json`. The page reads it again every 60 seconds.

| Field | Meaning |
|---|---|
| `likes_today`, `likes_goal` | food of the day and its goal |
| `followers` | picks Pidge's stage and moves the goals |
| `new_followers_today` | survival of the day |
| `daily_follower_goal_override` | `null`: goal is max(5, 1% of followers). A number forces it |
| `unfollows_today` | each one costs 1 heart |
| `day_status` | `alive`, `sick`, `critical` or `revived` |
| `reel_url` | https link of today's reel |
| `date` | day of the numbers, `YYYY-MM-DD`, Paris time |
| `updated_at` | time of the reading, like `2026-12-28T21:00:00+01:00` |
| `goals` | `status` is `LOCKED`, `REACHED` or `RELEASED` (then set `video_url`) |

Local preview: `python3 -m http.server 8123`, then http://localhost:8123

Credits: three.js (MIT), Inter font (OFL).
