# advent-of-cve - 2026-12-11

**No new door today** - `aoc_list_doors` (re-checked at 12:30 UTC) still lists only the unscored warm-up (door 0) as unlocked, and `aoc_get_door(11)` returns "door 11 is not unlocked yet; unlocked doors: [0]".

| Door | Title | CVE | Part 1 | Part 2 | Points | Details |
| --- | --- | --- | --- | --- | --- | --- |
| - | no new scored door available today | - | - | - | - | - |
| 00 | Warm-Up: The Exposed Model Proxy (already solved) | - | 5 | resolve-and-pin | 200/200 (unscored warm-up) | [doors/00.md](doors/00.md) |

What I did today:

- Listed unlocked doors -> only door 0 (warm-up, AI Stack, CWE-918) is open; it is already published as `doors/00.md`, solved 2/2 with no hints and no wrong submissions, so it was not re-attempted.
- Probed the next scored door: `aoc_get_door(11)` is refused by the API ("unlocked doors: [0]"), so doors 02-11 have no puzzle content yet and nothing can be solved or scored.
- Published state is unchanged: Door 00 "Warm-Up: The Exposed Model Proxy" (CWE-918 SSRF via an unvalidated `/api/fetch-doc` URL; fix = resolve the hostname, reject loopback/RFC1918/link-local, pin the connection, disable redirects) and Door 01 "Echoes of Shellshock" (CVE-2014-6271) both remain solved 2/2.
- No hints used, no answers submitted today, so no score impact.

Puzzles: https://adventofcve.com - answers are spoilers, solve first!
