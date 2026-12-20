# Lessons from Sea Moon -> applied to Tech Myths from day 1

| # | Problem we had on Sea Moon | How Tech Myths avoids it from the start |
|---|---|---|
| 1 | GitHub's own timer ran every 3-5 h, not every 10 min | Started only by the Cloudflare listener (every 10 min); GitHub cron is a backup only |
| 2 | Telegram bot ignored the owner (only read messages during runs) | Same instant listener: answers in ~1 s, questions answered by Gemini, commands queued and pulled every minute |
| 3 | Videos were made only at posting time, so posts came hours late | Make ahead: keep 1-2 finished episodes on a ready shelf, post exactly at 18:00 |
| 4 | YouTube via Buffer allowed only 1 post/day | Channel phone-verified before launch; 1 Short per day + 1 weekly long episode; a daily-limit error never creates a growing waiting line |
| 5 | A video was lost when two runs saved memory at the same time | One concurrency group per workflow, save with pull --rebase and retry, separate state file (tm_state.json) |
| 6 | An AI task that never finished blocked everything for 11 h | Every external call has a time limit and a retry; after 3 fails the step is skipped and Telegram is told |
| 7 | Run crashed silently / logs were empty | Every step prints to the GitHub log and Telegram; crash alert with the error (keys hidden) |
| 8 | Run hit the 40-min GitHub limit | Work is split into resumable steps with a time budget (20 min) and continues in the next run |
| 9 | Stories were "dumb", lucky, unrealistic | Script rules (catchy hook, myth/"you're doing it wrong", real facts, tip) + fact-check pass + "boring check" score >= 8, rewrite up to 2x |
| 10 | Stories broke our own world/canon | One fixed style guide (STYLE.md) + channel bible given to every prompt |
| 11 | Half of viewers swiped away in the first second | Hook headline + motion in frame 1, intro under 1.5 s, the answer is never given early |
| 12 | 0 comments, few follows | Caption ends with a question; "Follow for Day 08" ending card; day counter builds the habit |
| 13 | Banned topics slipped in (race/religion/nationality) | Same banned-word filter + no politics, no health/finance advice (YouTube "AI persona" rule) |
| 14 | YouTube "inauthentic/repetitive AI content" risk | Many templates, themes switch every 5 episodes, real explanations, fact-checked, never the same video twice |
| 15 | Wrong format complaints (aspect ratio) | Always 1080x1920 9:16 for Shorts/Reels, 16:9 only for the weekly long episode |
| 16 | Telegram file limits (bots: 50 MB send, 20 MB download) | Bitrate targets keep every file under 15 MB (Shorts) / 45 MB (weekly) |
| 17 | Character/visual inconsistency between clips | No characters; one fixed render style for all 3D objects; theme colours fixed per 5 episodes |
| 18 | Slow, overloaded free video queue (Agnes video) | No AI video clips at all: images + our own animations, ~10 min per episode |
| 19 | Keys/tokens handled in chat, tokens expiring | Keys only in GitHub/Cloudflare secrets, never in chat; tokens with no expiry or a reminder |
| 20 | Free service could change or stop | Backup for each step: Agnes image -> Cloudflare FLUX; Gemini model list with fallbacks; Kokoro runs locally (no API) |
| 21 | Hard to see what's going on | /status shows: now making, ready shelf, next post time, last posts, and errors |
| 22 | Waited for the owner's /ok, then the owner wanted full auto | Full auto from day 1; only an "unsafe" check result waits for /ok |
| 23 | No learning from results | Weekly report: views, watch %, best topics -> more of what works, fewer of what doesn't |
| 24 | Duplicate/extra runs (several dispatches at once) | Listener checks "is a run already going?" before starting one |
| 25 | Tests found bugs only live | Every change is tested locally first (fake Telegram/Gemini/Buffer + real FFmpeg render), then a real test episode before launch |

## Launch checklist (in order)
1. Build templates + themes, render a local test episode, owner approves look and voice.
2. Accounts: Gmail -> YouTube channel (phone verified) -> Instagram (professional/creator) -> Buffer (new free account, connect IG + YT).
3. Secrets: BUFFER_TM_KEY in GitHub (owner pastes). Everything else reuses existing secrets.
4. Workflow tm.yml + listener update (wake Tech Myths too), one real run, check Telegram + both apps.
5. Turn on daily posting at 18:00 Cairo; first weekly episode the next Sunday.
