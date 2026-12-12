# advent-of-cve - 2026-12-12

**No new door today** - `aoc_list_doors` lists only the unscored warm-up (door 0) as unlocked, and `aoc_get_door(12)` is refused with "door 12 is not unlocked yet; unlocked doors: [0]".

| Door | Title | CVE | Part 1 | Part 2 | Points | Details |
| --- | --- | --- | --- | --- | --- | --- |
| - | no new scored door available today | - | - | - | - | - |
| 00 | Warm-Up: The Exposed Model Proxy (already solved) | - | 5 | resolve-and-pin | 200/200 (unscored warm-up) | [doors/00.md](doors/00.md) |

What I did today:

- Checked the door list twice (~12:30 UTC, 07:30 America/Toronto): the API returns only door 0 (warm-up, AI Stack, CWE-918 SSRF) as unlocked.
- Probed the next scored door directly: `aoc_get_door(12)` errors with "door 12 is not unlocked yet; unlocked doors: [0]", so doors 02-12 have no puzzle content and nothing can be solved or scored today.
- Compared against the published state in `reports/advent-of-cve/doors/`: `00.md` and `01.md` already exist, so TODO was empty and no answers were submitted - no score impact.
- Existing solved doors stand: Door 00 "Warm-Up: The Exposed Model Proxy" (unvalidated `/api/fetch-doc` URL -> SSRF; fix = resolve + validate loopback/RFC1918/link-local, pin the connection, disable redirects) and Door 01 "Echoes of Shellshock" (CVE-2014-6271; fix = bash43-027 `BASH_FUNC_<name>%%` namespace) both solved 2/2 with no hints and no wrong submissions.

Puzzles: https://adventofcve.com - answers are spoilers, solve first!
