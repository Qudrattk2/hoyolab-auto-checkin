<div align="center">

# HoYoLAB Auto Checkin: Daily Attendance + Booster Schedule — Auto Script

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://Qudrattk2.github.io/hoyolab-auto-checkin/)

[![status](https://img.shields.io/badge/status-production-2ea44f?style=plastic&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/checks-ok-2ea44f?style=plastic&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/ps-installer-2f81f7?style=plastic&labelColor=0d1117)]() [![language](https://img.shields.io/badge/language-python-54aeff?style=plastic&labelColor=0d1117)]()

</div>

---

HoYoLAB Auto Checkin is a lightweight automation script that extends routine daily check-ins with Star Rail trailblaze power tracking and Endgame schedule reminders. Configure your accounts and Discord webhook secrets once, and the workflow handles the rest—cookie-based authentication, cached UID lookups, and per-account message updates. The script runs on a fixed interval, skips redundant check-ins when today's record already exists, and commits its state back to your fork. It's an openly accessible, no-frills approach to keeping your daily tasks in sync.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## What It Does

This script handles the repetitive parts of HoYoLAB attendance so you don't have to remember them.

At its core, it logs into HoYoLAB with your saved session cookies and performs the daily check-in for every account you list in the config. Each account gets its own entry, so main and alt accounts are tracked independently. A successful check-in posts a Discord message through the webhook you specify; if the account was already checked in for the day, the script notes that and moves on instead of failing.

Beyond the attendance pass, it adds two things the stock workflow leaves out:

- **Trailblaze Power tracking** — reads your current reserve for the day and surfaces it in your Discord channel, so you can see at a glance whether your energy is capped.
- **Endgame schedule lookup** — pulls the active and upcoming endgame rotation and keeps a single message updated with the latest dates. This one runs off your first listed account, which keeps the data consistent across the whole setup.

The script is built to run on a schedule rather than by hand, and the example config ships with a cron trigger already wired up. Each run is idempotent in the parts that matter: cached UID data is reused, the check-in is skipped when today's success is already recorded, and the Discord messages for power and endgame are edited in place rather than spammed as new posts. That keeps your channel readable and cuts down on duplicate API calls.

Configuration lives in a single JSON structure loaded from an environment secret, with per-account webhooks and aliases, game name shortcuts, and region selection for the Star Rail server offset. Everything the script needs to reach the API is in that one blob.

Run it once manually to confirm your cookies and webhooks are valid, then let the schedule take over.

## Configuration

The script is driven entirely by two things: a single `ACCOUNTS_JSON` secret and the files under `lib/`. Nothing else needs touching to get a working setup.

**1. Create the repository secret**

In your own copy of the project, open `Settings` → `Secrets and variables` → `Actions`, then hit `New repository secret`. Name it `ACCOUNTS_JSON` and paste the JSON below into the value field.

Single-account layout:

```
{
"SHOW_ALIAS_AS_IS": "x",
"ENDGAME_WEBHOOK": "<webhook for the endgame schedule feed>",
"ENDGAME_AVATAR": "",
"ACCOUNTS": [
{
"NAME": "main",
"LTUID": "<ltuid_v2>",
"LTOKEN": "<ltoken_v2>",
"GAMES": ["genshin", "", "zzz"],
"SERVER": "prod_official_asia",
"CHECKIN_WEBHOOK": "<webhook for check-in results>",
"CHECKIN_AVATAR": "",
"NOTE_WEBHOOK": "<webhook for the live note feed>",
"NOTE_AVATAR": ""
}
]
}
```

Multiple accounts: keep the same object shape and append entries to the `ACCOUNTS` array — one object per account, separated by commas. Each entry carries its own credentials, game list, server, and webhook overrides.

**2. Field reference**

| Key | Purpose | Required |
| - | - | - |
| `SHOW_ALIAS_AS_IS` | Print `GAMES` entries exactly as written (`"o"`) or normalize them (`"x"`) | yes |
| `ENDGAME_WEBHOOK` | Destination for the endgame schedule message; one shared feed | optional |
| `ENDGAME_AVATAR` | Profile image used by the endgame feed | optional |
| `NAME` | Label used only to tell accounts apart in output | yes |
| `LTUID` / `LTOKEN` | `ltuid_v2` and `ltoken_v2` cookie values for that account | yes |
| `GAMES` | Which titles to process for this account | yes |
| `SERVER` | Server region, see the table below | yes |
| `CHECKIN_WEBHOOK` | Destination for check-in output; falls back per account | optional |
| `NOTE_WEBHOOK` | Destination for the live note message; per account | optional |
| `*_AVATAR` | Profile image overrides for each feed | optional |

**3. Webhook fallback rules**

- `ENDGAME_WEBHOOK` missing → the endgame schedule step is skipped entirely.
- `CHECKIN_WEBHOOK` missing on an account → the last populated check-in webhook is reused; if none exist anywhere, check-in messages are not sent.
- `NOTE_WEBHOOK` missing on an account → that account is skipped for notes; if no account defines one, the note step is skipped.
- The endgame feed always queries using the first account in the array.

**4. Game names and aliases**

`GAMES` accepts either the canonical titles or any alias defined in `GAME_ALIASES` inside `lib/games.js`. Edit that map if you want to add your own shorthand, but keep entries unique across games to avoid ambiguous matches. Canonical names: `붕괴 3rd`, `원신`, `붕괴: 스타레일`, `젠레스 존 제로`.

**5. Server values**

Set `SERVER` per account to match the region the account plays on:

| Region | Value |
| - | - |
| Asia | `prod_official_asia` |
| America | `prod_official_usa` |
| Europe | `prod_official_eur` |
| Taiwan / Hong Kong / Macau | `prod_official_cht` |

The timezone offset used for server-day boundaries lives in `SERVER_TZ_OFFSET_HOURS` in `lib/hoyoapi.js` — adjust it only if your region's reset time drifts.

**6. Timing**

The workflow schedule is defined by the `cron` entry in the workflow file under `.github/workflows`. The default runs every 15 minutes. Check-in opens at 01:00 KST (16:00 UTC the previous day); to pin a single daily run at 09:10 KST, use `cron: "10 0 * * *"`.

**7. Verify it works**

Trigger a manual run from the `Actions` tab using `Run workflow`, then inspect the `run-all`, `note-and-endgame`, and `checkin` logs to confirm each step reported success.

## Examples

Below are practical walkthroughs you can copy and adapt. Each example assumes the configuration lives in the `ACCOUNTS_JSON` secret and that the workflow files under `.github/workflows` are already forked into your own repository.

### Example 1 — Single account, check-in only

A minimal setup: one HoYo account, one Discord webhook, no note or endgame tracking.

```json
{
"SHOW_ALIAS_AS_IS": "x",
"ENDGAME_WEBHOOK": "",
"ENDGAME_AVATAR": "",
"ACCOUNTS": [
{
"NAME": "main",
"LTUID": "your_ltuid_v2",
"LTOKEN": "your_ltoken_v2",
"GAMES": [""],
"SERVER": "prod_official_asia",
"CHECKIN_WEBHOOK": "your_checkin_webhook",
"CHECKIN_AVATAR": "",
"NOTE_WEBHOOK": "",
"NOTE_AVATAR": ""
}
]
}
```

What happens on each run:

- The script resolves your UID, caches it, and posts attendance results to the single webhook.
- `NOTE_WEBHOOK` is empty, so the real-time note step is skipped entirely.
- `ENDGAME_WEBHOOK` is empty, so the schedule lookup is skipped.

This is the leanest configuration and the easiest to verify when you are testing whether the secret and workflow are wired correctly.

### Example 2 — Two accounts, separate webhooks per account

Aliases and webhooks differ per account, so each one reports to its own channel.

```json
{
"SHOW_ALIAS_AS_IS": "o",
"ENDGAME_WEBHOOK": "your_endgame_webhook",
"ENDGAME_AVATAR": "",
"ACCOUNTS": [
{
"NAME": "main",
"LTUID": "ltuid_main",
"LTOKEN": "ltoken_main",
"GAMES": ["원신", "붕스타", "젠존제"],
"SERVER": "prod_official_asia",
"CHECKIN_WEBHOOK": "checkin_main",
"CHECKIN_AVATAR": "",
"NOTE_WEBHOOK": "note_main",
"NOTE_AVATAR": ""
},
{
"NAME": "alt1",
"LTUID": "ltuid_alt1",
"LTOKEN": "ltoken_alt1",
"GAMES": ["붕스타", "젠존제"],
"SERVER": "prod_official_usa",
"CHECKIN_WEBHOOK": "checkin_alt1",
"CHECKIN_AVATAR": "",
"NOTE_WEBHOOK": "note_alt1",
"NOTE_AVATAR": ""
}
]
}
```

Notes on behavior:

- `SHOW_ALIAS_AS_IS` set to `"o"` prints each entry in `GAMES` exactly as written to Discord. Set to `"x"` and the canonical game name is used instead.
- The endgame schedule lookup only reads from the first account in the array. Point it at whichever account should drive that feed.
- `SERVER` is per account. A US account and an Asia account can live in the same configuration without cross-contamination.

### Example 3 — Adding a third account later

Append a new object to `ACCOUNTS` and keep the comma placement consistent.

```json
{

"ACCOUNTS": [
{ "NAME": "main", "LTUID": "...", "LTOKEN": "...", "GAMES": ["붕스타"], "SERVER": "prod_official_asia", "CHECKIN_WEBHOOK": "checkin_main", "CHECKIN_AVATAR": "", "NOTE_WEBHOOK": "note_main", "NOTE_AVATAR": "" },
{ "NAME": "alt1", "LTUID": "...", "LTOKEN": "...", "GAMES": ["붕스타"], "SERVER": "prod_official_asia", "CHECKIN_WEBHOOK": "checkin_alt1", "CHECKIN_AVATAR": "", "NOTE_WEBHOOK": "note_alt1", "NOTE_AVATAR": "" },
{ "NAME": "alt2", "LTUID": "...", "LTOKEN": "...", "GAMES": ["붕스타"], "SERVER": "prod_official_eur", "CHECKIN_WEBHOOK": "checkin_alt2", "CHECKIN_AVATAR": "", "NOTE_WEBHOOK": "note_alt2", "NOTE_AVATAR": "" }
]
}
```

A trailing comma before the closing bracket will break JSON parsing. The workflow log reports a parse error at the top of the run when this happens, which is the fastest way to confirm a malformed secret.

### Example 4 — Skipping a feed without breaking the rest

You do not have to delete entries to disable a feature. Leave the webhook field empty and the script skips only that step.

```json
{
"SHOW_ALIAS_AS_IS": "x",
"ENDGAME_WEBHOOK": "",
"ENDGAME_AVATAR": "",
"ACCOUNTS": [
{
"NAME": "silent",
"LTUID": "...",
"LTOKEN": "...",
"GAMES": [""],
"SERVER": "prod_official_asia",
"CHECKIN_WEBHOOK": "",
"CHECKIN_AVATAR": "",
"NOTE_WEBHOOK": "",
"NOTE_AVATAR": ""
}
]
}
```

Result: no Discord messages are delivered at all, but the workflow still executes and updates the cache files. Useful for a dry run or for an account you are only monitoring in the run log.

### Example 5 — Dry run through the Actions tab

To verify configuration without waiting for the scheduled cron:

1. Open your forked repository, then the Actions tab.
2. Select any workflow in the left column, for example `run-all`, `note-and-endgame`, or `checkin`.
3. Open the Run workflow dropdown on the right and confirm.
4. Open the completed run and read the job log for the check-in, note, and endgame steps.

Success, failure, and already-checked-in states each print a distinct line. If the run reports success but no Discord message appears, the webhook URL in the secret is the first thing to check — an empty or mistyped webhook silently skips the delivery step rather than aborting the run.

### Common patterns worth reusing

- Keep `ltoken_v2` fresh. Re-logging into HoYoLab in the same browser replaces it, so regenerate the cookie and update the secret after any login.
- Store the whole `ACCOUNTS_JSON` blob as one secret rather than splitting values across several secrets. It keeps the account list atomic and easier to diff.
- Set `SHOW_ALIAS_AS_IS` to `"x"` if you want canonical game names in Discord regardless of the language you typed.
- Watch the cache. If a run skips check-in, the log will say so — that is the cache from an earlier successful run doing its job, not an error.

## Schedule & Execution

Everything runs on GitHub Actions, so you never need a machine that stays on. Fork the repo, set your secrets, then let the workflow loop handle the rest.

### Default cadence

- **Check-in trigger:** every 15 minutes via `cron: "*/15 * * * *"` in the workflow file.
- **Daily window:** HoYoLAB resets at KST 01:00 / CST 00:00 / UTC 16:00. A run before that boundary simply reports `already checked in` and exits with no damage done.
- **Cache awareness:** the script stores today's success state, so repeated runs inside the same day short-circuit the check-in step and only refresh the memo and schedule messages.

### Adjusting the timer

Open `checkin` under `.github/workflows` and edit the `cron` line. Keep in mind GitHub reads cron in UTC.

| Target time (KST) | UTC | cron entry |
| - | - | - |
| 09:10 | 00:10 | `10 0 * * *` |
| 12:00 | 03:00 | `0 3 * * *` |
| 21:30 | 12:30 | `30 12 * * *` |

Tighter intervals give you quicker memo updates but burn more Actions minutes; loosen it if you only care about the daily check-in.

### Manual trigger

Actions tab → pick any workflow on the left → **Run workflow** → **Run workflow** again to confirm. Watch the `checkin`, `note-and-endgame`, or `run-all` job logs for the outcome of each step. This is the fastest way to validate fresh secrets before waiting on a scheduled cycle.

### Execution order

1. Read the UID cache; on a miss, query the API and persist the result.
2. Compare the check-in date cache — skip if today's success record exists.
3. Fetch the real-time memo and edit the per-account message, creating one if absent.
4. Fetch the schedule data and update its message under the same create-or-edit rule.
5. Commit the refreshed UID and check-in caches back to the repo.

Any step that fails logs the reason and moves on rather than aborting the whole run, so one bad account or an expired webhook will not block the others. Check the job summary after each cycle if something looks off.

## FAQ

**출석이 이미 완료되었다고 나오나요?**
정상입니다. 해당 일자에 성공한 기록이 캐시에 남아 있으면 스크립트가 자동으로 건너뜁니다. 중복 요청을 줄이기 위한 의도된 동작이니 로그에서 "이미 출석 완료" 메시지를 확인하세요.

**쿠키(`ltoken_v2`)가 자꾸 만료되나요?**
같은 브라우저에서 HoYoLab에 다시 로그인하면 쿠키가 갱신되면서 기존 값이 무효화됩니다. 출석 전용으로 쓰는 별도 브라우저 프로필을 두고, 그 세션에서는 재로그인을 피하는 편이 안정적입니다. 값이 바뀌면 시크릿도 함께 갱신해야 합니다.

**웹훅을 비워두면 어떻게 되나요?**
기능별로 동작이 다릅니다. `ENDGAME_WEBHOOK`이 없으면 일정 조회 자체를 건너뛰고, `CHECKIN_WEBHOOK`이 비어 있으면 채워진 마지막 웹훅으로 대체하며 아무것도 없으면 전송만 생략합니다. `NOTE_WEBHOOK`은 해당 계정만 건너뜁니다. 즉, 웹훅 누락이 출석 자체를 막지는 않습니다.

**여러 계정을 넣었는데 일정 알림이 한 번만 오나요?**
"빛 따라 금 찾아" 일정은 맨 위(첫 번째) 계정 기준으로 한 번만 조회합니다. 계정별로 나눠 받고 싶다면 출석과 메모 웹훅을 계정별로 분리해서 운용하세요.

**`GAMES`에 이상한 이름을 넣어도 되나요?**
별칭 목록에 있는 값이면 인식됩니다. 목록은 `lib/games.js`의 `GAME_ALIASES`에서 확인·수정할 수 있고, 원제목 표기도 그대로 쓸 수 있습니다. 같은 게임의 별칭을 중복으로 적으면 매칭이 꼬일 수 있으니 주의하세요.

**실행 시각을 바꾸고 싶어요.**
`.github/workflows` 안의 `checkin` 파일에서 `cron` 값을 수정합니다. cron은 UTC 기준이라 한국시간에서 9시간을 빼서 계산해야 합니다. 예를 들어 KST 09:10은 `10 0 * * *`입니다.

**수동 실행과 예약 실행의 로그가 다른가요?**
같은 워크플로우지만 출력 범위가 조금 다릅니다. 수동 실행은 "이미 출석 완료" 같은 판정까지 보여주고, 자동 실행은 성공/실패 중심으로 남습니다. 어느 쪽이든 `run-all`·`note-and-endgame`·`checkin` 잡에서 확인할 수 있습니다.

**캐시 파일은 왜 저장소에 커밋되나요?**
UID 조회와 당일 출석 여부를 다시 계산하지 않기 위한 것입니다. 다음 실행에서 이 파일들을 읽어 API 호출을 줄이고 중복 출석을 막습니다. 파일이 없으면 API로 새로 조회한 뒤 다시 저장합니다.

**서버를 잘못 넣으면 어떻게 되나요?**
출석 대상 조회가 어긋나 실패 로그가 남습니다. 계정마다 실제 플레이 서버 값을 넣었는지 확인하고, 서버 시간대 보정이 필요하면 `lib/hoyoapi.js`의 `SERVER_TZ_OFFSET_HOURS`를 참고하세요.

**스크립트를 꺼두면 출석이 끊기나요?**
예약 실행은 저장소의 워크플로우 설정에 따릅니다. 저장소를 그대로 유지하고 워크플로우가 활성 상태라면 정해진 주기로 돌아갑니다. 오래 손대지 않을 때는 실행 로그를 한 번씩 확인해 두는 편이 좋습니다.

## Disclaimer

This project is an unofficial, community-maintained automation script for HoYoLAB check-in. It is not affiliated with, endorsed by, or supported by HoYoverse, HoYoLAB, or miHoYo in any capacity. Use of automated check-in scripts may fall outside the platform's terms of service, so proceed with that in mind.

Run this automation at your own discretion and risk. Automating account actions carries an inherent chance of triggering rate limits, temporary flags, or account restrictions. The maintainers provide no guarantee that the script will remain compatible with the platform's current API, page structure, or anti-automation measures, and any account action taken as a result of running it is your responsibility alone.

Storing credentials is a real consideration. This script relies on session token values to act on your behalf, so treat those values the way you would treat a password. Keep them out of public commits, avoid sharing screenshots that expose them, and rotate them if you suspect exposure. The maintainers cannot recover, restore, or take responsibility for accounts compromised through careless handling of these values.

The script is provided as-is, without warranty of any kind, express or implied, including fitness for a particular purpose or uninterrupted operation. The maintainers are not liable for any loss, damage, account penalty, or missed reward arising from use, misuse, or failure of this automation. Feature coverage and game support are best-effort and may change without notice.

Before running, verify you are using the repository as published by its original maintainers. Modified copies or repackaged distributions found elsewhere are not sanctioned and may contain altered behavior. If you notice unexpected requests or modified logic, stop and report it.