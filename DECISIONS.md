# Decision Log

Why things were built the way they were — not just what changed. New entries
go at the top. Each commit that makes a non-obvious call should get an entry
here, in addition to explaining itself in the commit message.

Context: `index.html` is a single-file bundle. The actual app source (a
custom `x-dc`/React template) lives inside a `<script type="__bundler/template">`
tag as a JSON-encoded string — it's not directly readable/editable as plain
HTML/JS. Edits go through a decode → string-replace → re-encode round trip.

---

## Hardened updateCampField against resurrecting a camp for no-camp weeks; "undefined" camp card traced to stale cache, not a live regression

**Report**: a live screenshot showed "THIS WEEK'S CAMP" back for 12월
5주 (late December, long past the camp-end cutoff), with "장소 ·
undefined" / "준비물 · undefined" — asking whether the "no camp after
September" decision had been reverted.

**It hadn't.** Every UI path that can set a camp field (the weekly
banner, each day's per-day label/location, the month view's camp bar and
its detail card) is already gated on real camp data existing, going back
to earlier entries in this log — confirmed by trying to reproduce the
edit in the current code: there is no longer a clickable "캠프 이름"
placeholder on a no-camp week's day card at all, so the exact interaction
that would produce this (typing into a per-day placeholder field) is not
possible against the code actually in this repo today.

**The "undefined" text is the signature of old code**: `updateCampField`
used to do `camp: { ...arr[weekIdx].camp, [field]: value }` — spreading a
`null` camp (silently a no-op in JS) left every field *except* the one
just edited simply absent from the object, so `camp.loc`/`camp.items`
read back as `undefined` and rendered literally as the text "undefined".
That exact bug, and the once-visible editable fields that could trigger
it, predate several fixes already in this log — strongly suggesting the
device that produced that screenshot was running a stale cached copy of
`index.html` (this file has no cache-busting and GitHub Pages/mobile
browsers can hold onto an old copy for a while), not the currently
deployed code.

**Hardened anyway**: added a hard guard to `updateCampField` — `if
(weekIdx >= FIRST_NO_CAMP_WEEK_IDX) return;` — so even a stale cached
page, or any future path that reaches this method, can no longer write a
camp value for a week past the cutoff. Also fixed the underlying
null-spread bug for legitimate camp weeks (`{ ...(camp ||
PLACEHOLDER_CAMP), [field]: value }`), so a field edit always produces a
complete camp object instead of one with silently-missing keys. Verified
the existing index-based migration (`FIRST_NO_CAMP_WEEK_IDX`, added
earlier) still force-nulls a seeded malformed partial-camp object
(`{name: "..."}`, no loc/items) on the next load regardless of this fix —
so even stale corruption already sitting in someone's `localStorage`
self-heals as soon as a current page load runs.

## 플레이데이트 button added to weekdays, not just weekends

`dayStatusOptions`/`statusOptions` only offered `["플레이데이트",
"생일파티"]` on weekends; weekdays got whatever `weekdayStatusLabels(key)`
returned (the seasonal toggle list, currently empty after school started).
Since a playdate can obviously happen on a weekday afternoon too, appended
"플레이데이트" to the weekday list as well — `생일파티` stays weekend-only
per the literal request ("평일에도 플레이데잇 버튼"), nothing else about
the weekend list changed. The underlying playdate mechanism already
worked for any day (it's keyed by `dayStatusOverride`/`playdateDetails`,
not gated on weekday/weekend), so this was purely an options-list change;
verified the button appears on a weekday and opens the same time/place/who
card as it does on weekends.

## Weekend dots in the month grid now reflect whether anything is actually scheduled

**Report**: "일정이 사라졌는데도 월간에 dot이 살아있네" — deleted a day's
activity via the activity card's X button, but the month view's dot for
that date stayed on.

**Cause**: `showDot` was `slot.day.hasCamp ? (this.dayHasBadge(day) ||
hasActivity) : true` — weekdays correctly checked for an actual badge or
activity, but weekends were hardcoded to always show a dot, regardless of
whether anything was actually scheduled. Deleting a weekend's only
activity (e.g. the recurring Sunday skate) couldn't make its dot
disappear no matter what, because the weekend branch never looked at
`hasActivity` in the first place.

**Fix**: dropped the hard-coded `true` branch — `showDot` is now
`dayHasBadge(day) || hasActivity` unconditionally, for weekday and
weekend alike. `dotColor` (blue for weekday, orange for weekend/holiday)
is untouched, so the color distinction remains; only whether the dot
shows at all now tracks real content on both kinds of days. Verified by
opening Sunday 2026-12-13 (which has the default recurring "Skate"
activity), confirming the dot is visible, deleting the activity via the
card's X, and confirming the dot's `visibility` flips to `hidden` in the
same render.

## Holiday label in the month grid: fixed vertical alignment vs. the dot, back to orange, slightly bolder

Another round on the same per-day holiday label: it sat ~3px higher than
a regular dot in neighboring cells, because the dot has `margin-top:3px`
inside their shared fixed-height container (added two entries back to
keep date numbers aligned) but the label span had no matching offset.
Added the same `margin-top:3px` to the label so both start from the same
position. Also reverted the color from black back to orange (`#F2600A`,
matching the rest of the app's holiday/weekend convention) and bumped the
weight from `400` to `500` — "slightly" bolder, not back to the `700` that
was rejected two rounds ago.

## Whole-week holidays (Winter Break, Mid-Winter Break) get the camp-bar position instead of a per-day label; holiday label unbolded; "Thanksgiving Day" shortened

Three small follow-ups in one pass:

**Not bold**: the per-day holiday text (`font-weight:700`) was heavier
than intended — dropped to `400`.

**Whole-week holidays reuse the camp-bar position**: for a holiday that
takes over an *entire* work week (Winter Break, Mid-Winter Break — as
opposed to a single isolated day like PA Day or Thanksgiving), repeating
the same label under all five day numbers was redundant. Instead, the
month grid's row-spanning camp-name bar — previously shown only for a
week with real camp data (`s.weeksData[weekIdx].camp`) — now also renders
when every weekday slot in that calendar row resolves to the *same*
`ORANGE_LABEL_DATES` entry, using that label in place of a camp name, same
bar position/style, no real camp data required. Deliberately computed
generically (checking "do all weekdays present in this row share one
label", not a hardcoded list of holiday names) rather than hardcoding
"Winter Break"/"Mid-Winter Break" — so it keeps working correctly if the
holidays list changes later, and correctly handles Winter Break's second
chunk spanning a month boundary (Dec 28 - Jan 1): checked against whichever
weekdays actually fall in that row, so a row showing only Mon-Thu (with
Friday in the next month) still resolves correctly. The per-day label is
suppressed for these dates (gated off the same flag) so it isn't shown
twice. The bar itself is non-interactive (`onClick: () => {}`) since
there's no camp detail to open for a holiday.

**"Thanksgiving Day" → "Thanksgiving"**: shortened only this one entry in
`ORANGE_LABEL_DATES`, per explicit instruction — Labour Day, Family Day,
etc. keep "Day". Since the map is the single shared source for every
place this label renders (month grid, weekly view, day-detail card), the
edit applies everywhere at once with no separate changes needed.

## Fixed date numbers jumping up on two-line holiday labels in the month grid

**Report**: "두줄 들어가는 칸에 숫자가 혼자 정렬 위로 튀지 않게" — in cells
where the holiday name wraps to two lines (e.g. "Thanksgiving Day"), that
date's number sat noticeably higher than its neighbors in the same row.

**Cause**: each cell is a flex column with `justifyContent: center`,
centering the number + whatever's below it (dot, or holiday text) as one
group. A two-line label makes that group taller than a one-line label or
a plain dot, so centering shifts the whole group — and therefore the
number — upward relative to cells with less content below it.

**Fix**: wrapped the dot/holiday-label area in a fixed-height (`18px`)
container, so every cell's number+content group is the same total height
regardless of whether 0, 1, or 2 lines render underneath. Verified by
measuring the actual rendered Y-position of the date-number span for Oct
11-14 (where Oct 12 is the two-line "Thanksgiving Day"): all four now sit
at the exact same pixel row, where before the fix 12 alone would have sat
higher.

## Holiday name text in the month grid recolored orange -> black

Quick follow-up to the entry right below: the holiday name text (e.g.
"Thanksgiving Day") was orange, matching the color used for these labels
everywhere else in the app — the user asked for plain black instead.
Nothing else about that change (size, wrapping, which cells get it)
changed.

## Holiday marker in the month grid: the actual holiday name as text, not a dot or bold text

Second follow-up on the same spot: the user rejected the bold-black-text
treatment too — not a color/weight change on the date number at all, but
the holiday's actual name (e.g. "Thanksgiving") printed as small text
right where the dot used to be, under the date number.

Replaced the single always-a-dot `<span>` with an `sc-if`/`sc-else`-style
pair driven by a new `hasHolidayLabel`/`noHolidayLabel` flag on each cell:
holiday weekdays render `ORANGE_LABEL_DATES[date]` as 7px orange text
(`#F2600A`, matching the orange already used for these labels everywhere
else in the app) instead of the dot; every other cell keeps the plain dot
exactly as before. Text wraps (`white-space: normal`, `overflow-wrap:
break-word`) rather than being truncated, so longer names like
"Thanksgiving Day" or "Mid-Winter Break" break onto a second line within
the cell instead of overflowing — verified visually across a two-word
label (wraps cleanly), a run of five consecutive "Winter Break" cells in
one row (no layout breakage), and the short single-word labels (PA Day,
Labour Day) that fit on one line.

## Holiday marker in the month grid switched from an orange dot to bold black date text

Right after the previous entry shipped, the user changed their mind on the
treatment: "휴일은 점 말고 검은 글씨로" — mark holidays with bold black date
text instead of the orange dot. Reverted the dot/`showDot` logic back to
plain weekday-vs-weekend (no `isWeekdayHoliday` special case), and instead
used that same flag to set the date number's color to literal `#000000`
(bold, `fontWeight: 800`) — distinct from `--color-text` (`#201e1d`, a dark
charcoal, not pure black) so the holiday genuinely reads as a different,
heavier black rather than blending in. Kept the existing precedence where
a manual `dayHolidayOverride` (red) still wins over everything, same as
before.

## Holiday dates get a weekend-orange dot in the month calendar grid

**Request**: mark holidays (PA Day, Labour Day, Thanksgiving, Winter Break,
etc. — `ORANGE_LABEL_DATES`) in the month view's calendar grid the same
way Sunday already stands out there. First asked for "same color as
Sunday" for the date *number*, but on inspection the date number's color
in that grid doesn't actually vary by weekday at all — the only thing that
already distinguishes weekend columns from weekdays there is the small dot
below each date (blue for a weekday, orange `#F2600A` for Sat/Sun).
Clarified with the user and went with: give holiday weekdays that same
orange dot instead of the usual blue one.

**Implementation**: the grid's per-cell `dotColor`/`showDot` previously
branched only on `slot.day.hasCamp` (actually "is a weekday", the flag's
real meaning despite its name, true for every Mon–Fri regardless of camp).
Added an `isWeekdayHoliday` check (`hasCamp && ORANGE_LABEL_DATES[slot.key]`)
and treat those cells like weekends for both color (orange) and visibility
(always shown, not gated on having a badge/activity) — consistent with how
a weekend's dot is unconditional too.

## "Today" view goes stale in a backgrounded tab — added a date-rollover check on resume, not just on load

**Report** (immediately after the Sunday fix above): "매번 새로고침 해야만
오늘로 오고 그냥 앱을 열면 전주가 먼저 떠" — only a manual refresh brings the
view to today; just opening the app (without refreshing) shows last week.

**Why the previous fix wasn't enough**: `withFreshIndices()` only runs
inside `componentDidMount`'s data-restore path — i.e., once per actual page
load. A phone browser tab that's bookmarked/home-screened and left open
overnight is typically suspended or bfcache'd, not unloaded — reopening it
resumes the exact same page instance instead of re-running React's mount
lifecycle. So `weekIdx`/`monthIdx` (and the "today" they were computed
against) stay frozen at whatever they were the last time the page was
genuinely loaded, until something forces an actual reload.

**Fix**: track `_lastKnownToday` from `componentDidMount`, and listen for
every plausible "this tab is alive again" signal — `visibilitychange`,
`pageshow` (which also fires specifically on bfcache restores, distinct
from a fresh load), and `focus`. On any of them, compare the current
`getTodayKey()` against `_lastKnownToday`; only if the calendar date has
actually advanced does it recompute `weekIdx`/`monthIdx` via the same
`withFreshIndices()` used on load (and bump `selectedKey` forward too, but
only if it was still pointing at the old "today" — a day the user
deliberately navigated to in month view is left alone).

Checking for an actual date change (not just re-running on every focus
event) matters: naively resetting the view on every tab-focus would undo
the user's own navigation any time they switched apps and back, even
within the same day. Verified both directions with Playwright: advancing
the mocked clock across midnight and firing the events without a reload
correctly snaps the view to the new day's week; refocusing without the
date changing, after the user had manually navigated to an unrelated week,
leaves that navigation untouched.

## Fixed: opening the app on a Sunday showed last week instead of this week

**Report**: "스케줄러 열면 해당하는 날을 먼저 보이게 해야하잖아? 근데 일요일에
전주를 보여줌" — opening the app should land on today's week, but on
Sundays it landed on the previous week instead. Every other day of the
week opened correctly; only Sunday was wrong.

**Root cause**: the initial React state's `weekIdx` is computed once, at
construction time, from `SEASON_START_DEFAULT` ("2026-06-29", a Monday) —
before `restoreLocalSnapshot()`/`initSync()` have even run. Both of those
explicitly `delete data.weekIdx` before merging in the restored/synced
state (so a stale "last viewed week" never sticks — this was intentional,
going back to the very first fix in this project: always open on today's
week, not wherever it was last left). But nothing ever recomputed
`weekIdx` afterward using the *actual* restored `seasonStart`. For this
user, the real saved `seasonStart` is "2026-06-28" — a Sunday, one day
earlier than the code's default — so their season's week boundaries run
Sunday→Saturday, not the default's Monday→Sunday.

That one-day offset between the two schemes only produces a *different*
week index on the exact days where the two disagree about which week a
date belongs to — and because the schemes are both 7-day chunks offset by
exactly 1 day, that disagreement happens only on the real week-start day
(Sunday, for this user): under the Monday-based default scheme, Sunday is
still the *last* day of the previous chunk, one index behind where the
real Sunday-based scheme places it. Monday through Saturday, both schemes
happen to floor-divide to the same index, so the bug was invisible six
days out of seven — which is exactly why it looked like a Sunday-only
glitch rather than a general off-by-one.

**Fix**: added `withFreshIndices()`, called from both `restoreLocalSnapshot`
and `initSync`'s remote-apply branch right when the real `seasonStart`/
`seasonTotalDays` become known, recomputing `weekIdx` (and `monthIdx` the
same way) from those actual values via the same `computeWeekStarts` /
`getDefaultWeekIdx` functions the rest of the app already uses — instead
of leaving whatever the constructor guessed from the hardcoded default.

**Verification**: reproduced with Playwright by fixing the browser clock to
Sunday 2026-09-13 09:00 America/Toronto and seeding `seasonStart:
"2026-06-28"` — before the fix, the app opened on 2026-09-06→09-12 (last
week); after, it opens on 2026-09-13→09-19 with today as the first day.
Re-checked Wednesday, Saturday, and the following Sunday to confirm the
rest of the week (and the next boundary) still resolve correctly, and
confirmed a fresh user with no saved season (using the code's own Monday-
based default) was unaffected.

## Stale-camp migration switched from date-string to index comparison — the previous fix didn't actually clear the user's live data

**What happened**: right after merging the previous entry's fix, the user
sent a live screenshot showing 9월 2주's camp card still present — not with
old placeholder text, but with a real, non-null camp named "Back to
School". The migration added in the previous round compared each week's
stored `start` date string against `FALL_STATUS_CUTOFF` ("2026-09-07"), and
that comparison silently failed for this user.

**Root cause**: this app has a known, previously-diagnosed drift — this
user's real, saved `seasonStart` is "2026-06-28", one day earlier than
`WEEKS_DATA_DEFAULT`'s hardcoded "2026-06-29". Season weeks are chunked in
7-day blocks from `seasonStart`, but each `weeksData[i].start` field is
just whatever literal string was in `WEEKS_DATA_DEFAULT` at the time that
entry was first appended by `patchMissingDefaults` — it was never
recomputed from the user's actual `seasonStart`. So the *displayed* "9월
2주" (whatever real calendar week that is for this user) doesn't
necessarily carry a `start` field equal to `"2026-09-07"`, and the
`>=` string comparison can miss it — which is exactly what happened.

**Fix**: stopped trusting the `start` field for this decision entirely.
`WEEKS_DATA_DEFAULT.findIndex(w => w.camp === null)` gives the *index* of
the first no-camp week — a fact about the code's season definition, not
about any particular saved date string — and the migration now force-nulls
`camp` for every `weeksData` entry at or past that index, regardless of
what its `start` field says. Array index alignment with
`WEEKS_DATA_DEFAULT` is guaranteed by `patchMissingDefaults`'s own
append-only extension logic (new entries are always appended at
`weeksData.length`, preserving position), so comparing by index is robust
to the season-start drift in a way date-string comparison never was.
Verified by reproducing the exact failure: seeded a snapshot with
`seasonStart: "2026-06-28"` and a real non-null "Back to School" camp
at index 10 with a `start` of "2026-09-06" (not "2026-09-07") — the old
date-string check would (and, per the live report, did) miss this; the
new index-based check clears it on load.

## Camp placeholders ("캠프 이름"/"장소"/"준비물") fully hidden once a week has no camp — weekly cards, month-view detail card, and a stale-data migration

**Root cause**: hiding the "THIS WEEK'S CAMP" *summary* card (previous entry
below) wasn't the whole story. Every individual weekday day-card — both the
weekly view's per-day label/location fields and the month view's day-detail
card's name/location/supplies fields — independently call `campFor(weekIdx)`
and show its result, falling back to `PLACEHOLDER_CAMP` ("캠프 이름" / "장소"
/ "준비물") whenever a week's `camp` is `null`. Once school started and
`camp: null` became the default for every week from 2026-09-07 on, every
single weekday kept showing these three placeholder labels — the user
caught it via a live screenshot of the month-view detail card for 10/20
still showing "캠프 이름 / 장소 / 준비물" front and center, and separately
asked to have "9월 2주" cleared entirely.

**Fix**: added a `hasCampData` check (`weeksData[weekIdx].camp` truthy) at
each of these render sites, reusing/repurposing the `showCampLabel`/
`showLoc` flags in the weekly view (previously wired to a dead, always-true
`NO_CAMP_INFO_DAYS` constant) and adding a matching `detailShowCampInfo`/
`detailShowCampLoc` pair for the month-view detail card, including a new
gate around the 준비물 (supplies) line that had no visibility gate at all
before. PA Day/holiday dates are a deliberate exception for the *name*
field only (still shows "PA Day" etc. in orange) but never for location or
supplies — while fixing this, found and fixed the same leak for supplies:
the earlier PA-Day-location fix only blanked `detailCampLocField`, not
`detailCampItemsField`, so a day like 9/2 (PA Day, inside a week that still
had a real camp before the cutoff) was still showing that camp's 준비물
text under the orange "PA Day" label.

**The stale-data problem this doesn't fix on its own**: this app persists
`weeksData` fully client-side and `restoreLocalSnapshot`/`initSync` replace
state with `{...prev, ...saved}` — so a week's `camp` value, once saved
non-null in an older session, keeps overriding the code's `camp: null`
default forever, regardless of what the current code says. This is why the
9월 2주 camp card was still showing live even after the card was gated on
`hasCampThisWeek`/`weeksData[idx].camp`: the *code's* default was already
`null`, but the *user's own saved data* for that week predated this season's
"no more camp after Sep 7" decision and still had a real camp object in it.
Fixed by adding a step to `patchMissingDefaults()` (which already runs on
every load, local and synced) that force-nulls `camp` for any saved week
whose `start` is on/after `FALL_STATUS_CUTOFF`, regardless of what's
currently stored there. This is a deliberate, narrow exception to the
"never overwrite a user's existing entry" rule that governs the rest of
`patchMissingDefaults` — justified because camp-after-school-starts isn't a
user preference that could legitimately differ, it's a season fact the app
already asserts via `WEEKS_DATA_DEFAULT`, and the user has already twice
explicitly confirmed there is no camp once school starts. Verified against
a simulated pre-existing snapshot with a leftover non-null camp on the
2026-09-07 week: after one load, `patchMissingDefaults` nulls it out, the
card and all three placeholder fields disappear, and the null persists
back into `localStorage` so it doesn't need to re-run indefinitely.

## 5-day cycle shown as "WED(3)" inline instead of a small number above the day; added a "생일파티" (birthday party) weekend button

**Cycle number moved inline**: the initial version placed the cycle number
in its own small (7px) text absolutely positioned above the day-of-week
label. The user asked for a simpler, less visually separate treatment
instead: append it in parentheses directly after the day-of-week text, in
the exact same font/size/weight as the day-of-week itself — e.g. `WED(3)`.
This also simplified the markup back down: no more `position:relative` /
`position:absolute` wrapper, just the cycle number as a second inline
text node (via `sc-if`) inside the same `<div>` as the day label, so it
automatically inherits that div's styling instead of needing its own.

**생일파티 (birthday party) added as a second weekend button**: same
mechanism as 플레이데이트 — same toggle, same time/place/who detail card,
same removable-pill behavior — just a second possible label. Rather than
duplicate the playdate-specific card and fields, generalized the existing
plumbing: `hasPlaydate`/`detailHasPlaydate` are now derived from whichever
of `["플레이데이트", "생일파티"]` is active in `dayStatusOverride` (checked
in that order), and the card's title text now reads that active label
instead of being hardcoded to "플레이데이트". `computeDayBadges` skips
both labels from the generic pill list (both get the special card
instead). The two labels still share one `playdateDetails[dayKey]` details
record (time/loc/who) rather than a fresh per-label store — acceptable
since a given day realistically has at most one of these active at once,
and keeping the existing state key avoids any migration for the playdate
details users have already entered.

## 5-day school cycle indicator, pizza day pill removed, PA Day/holiday location & time cleared, camp card hidden once camp season ends

**5-day cycle (Day 1–5)**: the school runs classes on a 5-day rotating
cycle (not tied to the calendar weekday), and the user wanted that number
shown small, centered, directly above the day-of-week label on every daily
card (weekly view and the month view's day-detail card). `WebFetch` to
`www2.yrdsb.ca` is blocked in this environment, so the user sent 6
screenshots of the official "YRDSB Elementary 5 Day Cycle" Google Calendar
(Sep 2026 – Mar 2027) as the source. All 114 date→day entries were
transcribed from those screenshots into a `CYCLE_DAY_DATES` map and
verified with a mod-5 continuity check (skip weekends/holidays/PA days,
otherwise increment 1→2→3→4→5→1… with no reset, including across Winter
Break) — the check passed cleanly across every entry, so the transcription
was trusted as-is rather than re-derived from a computed rule (a computed
rule would in fact have been wrong: Sep 1 and Sep 4, 2026 carry no cycle
day despite not being holidays, an undocumented pre-cycle-start exception
only visible in the real calendar).

Implementation-wise, the number is positioned with `position:absolute;
bottom:100%` inside the (now `position:relative`) day-of-week `<div>`,
rather than restructuring the row into a flex column. That keeps the
existing `align-items:baseline` row layout (and its alignment with the
date number next to it) completely untouched — an absolutely-positioned
child is taken out of flow, so it can't shift the baseline the browser
computes for the row.

**피자데이 pill removed for the fall/school-year period**: `weekdayStatusLabels`'s
fall branch now returns `[]` instead of `["피자데이"]` — there are no more
manually-toggled weekday statuses once school starts (PA Day/holidays are
now purely calendar-driven via `ORANGE_LABEL_DATES`, not a toggle).

**PA Day / holiday dates no longer show a location or activity time**: the
user pointed out a real visible bug — a holiday like PA Day was still
showing a stale location string (e.g. "OO 커뮤니티체육관") underneath the
orange label, left over from the day being treated as a normal camp/weekday
slot. Fixed by blanking `locField`/`detailCampLocField` alongside the
existing orange label-text override, and by suppressing `showMeta` (which
drives the time+location row) in `buildDayActivities` for any activity that
falls on an `ORANGE_LABEL_DATES` day. On a day off, there's no time or
place to show.

**"THIS WEEK'S CAMP" card now hides once a week has no camp**: previously
this card (and, in month view, its per-week camp-name bar/button) rendered
unconditionally for every week, camp or not — once the season passed into
the no-camp school year (`camp: null` for every week from 2026-09-07
onward), it kept showing as an empty placeholder card with editable
"캠프 이름 / 장소" fields and blank Drop off/Pick up times, which is exactly
what the user flagged as looking wrong. Gated on a new `hasCampThisWeek`
(weekly view) / a truthiness check on `weeksData[weekIdx].camp` (month
view's camp bar, which in turn gates whether its "open detail" card can
ever be reached) — the card and bar simply don't render for camp-less
weeks now. This only touches the weekly *summary* card; the per-day
generic label/location field on individual day cards (used for ad-hoc
notes even outside camp season) is unchanged, since that wasn't what was
reported as broken.

## YRDSB school-board holidays added, orange, same mechanism as PA Day

**Decision**: generalized `PA_DAY_DATES` (a list) into `ORANGE_LABEL_DATES`
(a date → label map) and added the York Region District School Board's
2026-2027 holidays: Labour Day (2026-09-07), Thanksgiving Day
(2026-10-12), Winter Break (2026-12-21 through 2027-01-01, weekdays only),
Family Day (2027-02-15), and Mid-Winter Break (2027-03-15 through
2027-03-19). Same override, same position, same orange as PA Day — the
label text just comes from the map instead of being hardcoded to "PA Day".

**Sourcing**: Labour Day, Thanksgiving, Winter Break, and Family Day dates
came from a screenshot of yrdsb.ca the user shared, but that screenshot was
cropped before showing Mid-Winter Break's dates. Rather than guess, looked
it up (web search, corroborated by two independent results) — Monday
2027-03-15 through Friday 2027-03-19. Flagged to the user that this one
date range is sourced differently (search, not their screenshot) so they
can double-check it against their own reference.

**Mid-Winter Break currently has no visible effect**: the season only runs
through 2027-02-25 right now, before March. The dates are in the map
regardless — if the season is extended into March later, this holiday
shows up with no further changes needed, same as how `PA_DAY_DATES`/
`ORANGE_LABEL_DATES` needs no `patchMissingDefaults()`-style migration
(it's a code constant read at render time, not saved state).

## PA데이 reverted to a hardcoded date list, not a toggle

**Decision**: undid the previous entry's PA데이 status-toggle/badge feature
entirely (removed it from `weekdayStatusLabels`, reverted the per-badge
`pillColor`/`pillBg` mechanism back to the plain hardcoded accent color).
Replaced it with a fixed `PA_DAY_DATES` list of five specific dates; on
those dates, the weekday's camp-name-field display (the bold title at the
top of the day card / day detail card — the same spot a real camp's name
would show) is overridden to read "PA Day" in orange (`#F2600A`), rather
than "캠프 이름" or whatever placeholder would otherwise show there.

**Why override the label field instead of adding a new element**: these
are individual specific dates, not a whole week, so the change can't go
through `campFor()`/`WEEKS_DATA_DEFAULT` (that's a per-week assignment,
shared by every weekday in the week). Building `labelField`/
`detailCampNameField` already happens per individual day, so overriding
`.value` (and `.textColor` / `.textStyle.color` for the weekly vs. detail
card, respectively) right after they're built is the smallest change that
reaches exactly the five named dates and no others. Left `locField`/
`detailCampLocField` untouched — the user only asked about the "활동명"
(activity name) position, and 5 of the dates fall inside what's still
technically camp season, so leaving location alone is arguably correct too
(their real camp still has a real location that week).

**Why this needed no patch-forwarding**: unlike the season/`weeksData`
changes earlier in this log, `PA_DAY_DATES` isn't part of saved state at
all — it's a plain code constant consulted at render time — so it applies
immediately to a live app with existing saved data, no
`patchMissingDefaults()`-style migration needed.

## Week-of-month labels recomputed sequentially; PA데이 badge colored orange

**Decision one — week labels**: replaced the per-week, independent
"week-of-month" calculation (`ceil((date + firstWeekday)/7)`, applied only
to a week's *start* date) with a sequential `computeWeekLabels()` that
tracks a running (month, week number) across the whole season. A week that
spans two months now goes to whichever month it has more than 4 days in —
the later month if so, otherwise it continues the earlier month's count.
Critically, this is computed as a running sequence, not a one-off override
for a single flagged week: reclassifying one transition week into the next
month correctly shifts every later week's number within that month too,
instead of leaving a gap or a duplicate.

**Why this surfaced now**: the user's actual live `seasonStart` (visible in
a screenshot: "2026.06.28 – ...") is one day earlier than this repo's
`SEASON_START_DEFAULT` ("2026-06-29") — their saved snapshot has carried
that value since before this repo existed, and (per the "Default view"
entry) a saved `seasonStart` always wins over the code default, so this was
never going to show up by checking the code's own dates. With their real
2026-06-28 start, the week spanning 2026-08-30–09-05 has 5 days in
September and only 2 in August — under the old algorithm it was labeled by
its start date ("8월 5주"); under the new rule, correctly "9월 1주". Verified
by reproducing their exact `seasonStart` value and confirming that specific
relabel, not just eyeballing the general rule.

**Decision two — PA데이 badge color**: when a day's "PA데이" status badge is
active, its pill uses orange (`#F2600A`, the same orange the "+ 활동"/"+ 메모"
buttons use) instead of the app's theme-accent color every other status
badge uses. Added `pillColor`/`pillBg` per badge in `computeDayBadges()`
(defaulting to the existing accent color for every other label) rather than
hardcoding the color in the markup, so only PA데이 changed and nothing else
did.

## Weekday status options swap for the school year (워터플레이/수영/필드트립 → PA데이)

**Decision**: from 2026-09-07 onward (the same date camp season already
ends — "9월 2주," see the season-extension entry below), a weekday's status
options change from `["워터플레이", "수영", "피자데이", "필드트립"]` to
`["피자데이", "PA데이"]`. 피자데이 stays either way since it still applies
during the school year; the three summer-camp-specific labels are replaced
by PA데이 (a school PA/professional-activity day). Implemented as one
`weekdayStatusLabels(dateKey)` function shared by both the weekly view and
the day detail card, keyed off the date string, rather than duplicating the
cutoff logic — same reasoning as reusing `FALL_STATUS_CUTOFF` matching the
existing camp-end date rather than inventing a new one.

## Season extended again, to 2027-02-25

**Decision**: same mechanism as the 2026-12-31 extension — grew
`WEEKS_DATA_DEFAULT` from 27 to 35 weeks, all new weeks `camp: null`. The previous last entry (2026-12-28, 4 days) became a full
7-day week again, for the same reason as before: the real week-chunking is
a pure function of total days from the season start, oblivious to this
array's own `days` values, so a longer season always re-expands whatever
was previously the trailing partial week. `patchMissingDefaults()` already
handles delivering this to users with an already-saved (shorter) snapshot
— verified again here by simulating a saved 27-week snapshot with
`seasonTotalDays` already pointing at the new end date, and confirming
reload grows `weeksData` to 35 with no camp on the new weeks.

## GROCERIES tab replaced with MEAL PLAN only (store lists removed)

**Decision**: renamed the "GROCERIES" tab button to "MEAL PLAN," removed the
한인식품점/로컬마트/확정 식단 sub-nav entirely, and made the confirmed-menu
content (아침/점심/도시락/저녁 categories) render unconditionally as the only
thing in that tab — no more sub-tab to click through to reach it.

**What was left alone on purpose**: the grocery-list state and methods
(`groceryData`, `groceryChecked`, `GROCERY_DEFAULT`, `toggleGroceryChecked`,
`addGroceryItemImpl`, `renameGroceryItem`) still exist but are now fully
unreferenced by anything rendered. Removed the render-time view-model glue
that only existed to wire up the deleted UI (`isKoreanStore`/`isLocalStore`/
`isMenuView`, `selectKorean`/`selectLocal`/`selectMenu`, the three
`storeXStyle` values, the grocery add-item input handlers, `clearChecked`,
and the `groceryItems` list computation) since that was directly and
unambiguously dead once the markup no longer used it. Didn't go further and
strip the underlying state fields/methods/constant — that reaches deeper
into the state shape (what a fresh install initializes, what a saved
snapshot carries) for no behavioral difference, since inert unused state is
harmless. If the store-list feature is confirmed gone for good, that's a
reasonable follow-up cleanup, not a must-do-now one.

## Season extended to 2026-12-31, camp ends, fall recurring activities added

**Decision**: extended `WEEKS_DATA_DEFAULT` from 10 weeks (ending
2026-09-04) to 27 weeks (ending 2026-12-31) — the last real camp
("서머 스포츠 올림픽," week index 9) is unchanged, and every week from
index 10 onward gets `camp: null` (school has started, no more camps).
Added four new recurring activities for 2026-09-21 through 2026-12-20
(inclusive of both boundary weeks): Skate Sun 11:10–12:10 and Wed
4:00–5:00 at Maple, Swimmer 7 Sat 10:00–11:00 and Tue 4:30–5:30 at
Carreville Community Center — seeded via the same
weekday-template + explicit-date-list pattern the existing summer
Sat/Sun/Mon activities already used.

**Why there's no week literally labeled "9월 1주"**: the app labels each
week by its *start date's* week-of-month, and week boundaries are fixed
7-day blocks counted from the season start — they don't reset at month
boundaries. The last camp week (starts 2026-08-31) already runs past
September 1st before hitting the next boundary (2026-09-07, "9월 2주").
So "camp ends starting 9월 1주" became "camp ends starting 9월 2주," which
is the closest the underlying date math allows; flagged this back to the
user rather than silently picking one interpretation.

**The harder problem: this data lives in two places.** The code's
`WEEKS_DATA_DEFAULT`/seed arrays are only the *fresh-install* default —
the user's actual live app already has months of hand-entered data sitting
in their browser's `localStorage`, and `restoreLocalSnapshot` completely
replaces `weeksData`/`dayActivities` with whatever's saved there (a plain
object spread, not a per-key merge — see the "Default view" entry below,
which already established this same fact for the view-state fields).
Just editing the code would have had **zero effect** on their real app:
their shorter, older arrays would keep winning every load, forever.

Added `patchMissingDefaults()`, called after both the local-restore and
the remote-sync-restore paths settle. It's deliberately narrow: append
weeks to `weeksData` only past the user's *current* array length (never
touches an index they already have — including their own edits to the
last camp), and add a `dayActivities` entry for a date only if that date
has *no* entry at all yet. A deleted activity is `[]` in this app (see
`deleteDayActivity`), which is truthy — so patching only fires for dates
that were never seeded, never for ones the user intentionally emptied.
Verified by simulating an old, pre-extension saved snapshot (10-week
array, a hand-edited camp name, a deleted activity, a camp review) and
confirming a reload adds the new weeks/activities while leaving every one
of those four things untouched, and that repeated reloads don't
double-append.

## Camp review box: no resize handle (PR #9)

**Decision**: turned off `resize: vertical` (and the corner grip icon that
comes with it) once the box was already auto-growing to fit its content.

**Why**: manual resize and auto-grow both changing the same `height` fight
each other — the grip invites a manual drag that the next keystroke would
immediately overwrite anyway. With auto-grow in place, the grip was a
leftover affordance with no real use, so it's gone rather than reconciled.

## Camp review box: auto-grow to fit content (PR #8)

**Decision**: box height now recalculates on every keystroke and on every
`onStateSettled()` (which already fires after each state update, e.g.
switching weeks), floor at the ~84px minimum, no cap.

**Why / how**: this needed `element.style.height` to be set imperatively
from JS after measuring `scrollHeight`. That only works if the *stylesheet*
never declares `height` with `!important` for the element — a plain inline
style (however it's set, including via JS) always loses to an `!important`
stylesheet rule, no exceptions. The app's global `.input` rule forces
`height: 1lh !important`. Once the review textarea's own class stopped
declaring a fixed height (to let it grow), that global rule became the only
declared `height` and silently overrode every JS resize. Fix: dropped the
`input` class from the two review textareas entirely, so nothing else in the
stylesheet has a say over `height`. The dedicated `.camp-review-input` class
already re-declares every other visual property it needs, so nothing was
lost by decoupling it from `.input`.

## Camp review box: no border / no corner radius (PR #7), textarea instead of input (PR #6)

**Decision**: switched the review field from `<input>` to `<textarea>`
(so long reviews wrap instead of scrolling off-screen), then on follow-up
feedback stripped the border and `border-radius` so it reads as part of the
card rather than a separate boxed element.

**Why this took two PRs to land at all**: `style="height: 84px !important"`
written inline (via the template's `style="..."` string) does **not** work
in this app. The React runtime sets inline styles through the DOM `style`
*property* API (`el.style.height = value`), and that API silently drops any
value containing the literal text `!important` — it's only meaningful when
parsed from real CSS text (a stylesheet rule, or the raw HTML `style`
attribute parsed by the browser's HTML parser, not JS). Since the app's
global `.input { height: 1lh !important }` rule outranks a plain (non
-important) inline override regardless of specificity, the only way to win
was a real stylesheet rule (`.camp-review-input { height: ... !important }`
in the `<style>` block) with higher specificity. This class of bug (inline
`!important` silently doing nothing) came up twice in this session — see the
entry below too.

## Camp review input: separate feature, gated on "week has ended" (PR #5)

**Decision**: a plain always-visible textarea at the bottom of the "THIS
WEEK'S CAMP" card (weekly banner *and* month-view camp card, reading/writing
the same `campReviews[weekIndex]` state so they stay in sync), shown only
once a real camp is assigned *and* that week's last day is before today.

**Why gated this way**: showing it unconditionally would surface an empty
prompt for camps that haven't happened yet, which reads as premature. The
condition intentionally mirrors "the week is actually over," not "today is
the last day" or similar — a week is either fully in the past or it isn't.

**Process note**: this one was mocked up locally (screenshots sent, three
open questions asked — placement, whether month view should share the data,
plain text vs. something richer) and held back from `main` until explicitly
approved, per the user's request to review the design before it deploys
(this repo is served live via GitHub Pages, so merging to `main` *is*
deploying). Everything after this entry in the log went through the normal
build → PR → merge flow without a pre-deploy mockup step, since it was
either small/mechanical or directly requested.

## Playdate: separate feature from Activity, own banner (no pill) (PR #3, follow-ups)

**Decision**: reverted an earlier "add 누구랑 (who) to every Activity"
change, and instead gave "플레이데이트" (playdate) its own 시간/장소/누구랑
fields in a dedicated card, shown only when that status is toggled on for a
day. Later removed the redundant pill badge that also appeared for that
status, so the fields card is the only visual indicator (with its own ×
to remove it).

**Why the reversal**: Activity covers scheduled, structured things (swim
class, basketball) — a "who" field doesn't make sense there. The original
implementation was chosen from a menu of options the user picked, but once
built and seen in context it was clearly wrong for the underlying concept.
Kept as a lesson: when a feature choice is between "reuse an existing
mechanism" vs. "model this as its own thing," prefer showing a concrete
mockup before committing to the reuse path, since the tradeoff is often
only obvious once rendered.

## "일정 없음" (no schedule) made to actually work (PR #2)

**Decision**: the "no schedule" placeholder text and its layout were driven
by a hardcoded `NO_CAMP_INFO_DAYS = {}` constant that is *always* empty —
so the flag was permanently `false` everywhere and the text could never
render, in the original code as received. Replaced it with a dynamic check
(no activities *and* no label/location text set) in both the weekly view
and the day detail card, and gave the weekly view the same
non-overlapping flex layout the detail card had already been fixed to use
(PR #1) — because once the text could actually appear, the weekly view's
old `position: absolute` button placement had the same overlap risk that
had already been fixed in the detail card.

**Why this was worth digging into rather than patching the symptom**: the
original bug report ("생일" → corrected to "생긴," i.e. newly-appeared dates
after extending the season range) only reproduces when a day has genuinely
no schedule — which never happened before this fix, since the flag was
dead. Fixing only the layout (PR #1) without this would have left the
underlying feature non-functional; the overlap symptom and the "text never
shows" bug were the same root cause wearing two hats.

## Default view = weekly tab, today's date, on every launch (PR #1)

**Decision**: `restoreLocalSnapshot()` and the remote-sync merge in
`initSync()` now explicitly strip `tab`, `viewMode`, `weekIdx`, `monthIdx`,
and `selectedKey` from whatever gets merged into state — everything else
(camp data, notes, activities, etc.) still restores normally.

**Why**: the state's own defaults already computed "today's week, schedule
tab" correctly — `getDefaultWeekIdx()` etc. were right. The bug was that
`restoreLocalSnapshot` unconditionally spread saved `localStorage` state
(including whatever tab/week/month the user had last been looking at) over
those defaults, silently overwriting them on every load. The fix targets
exactly the fields that represent "where you are," leaving "what's in the
schedule" alone.

---

## Working notes on this codebase's quirks (for future edits)

- **`</` inside the embedded JSON string must stay escaped as `</`.**
  The original bundle escapes every `</` this way so that literal
  `</script>` sequences inside the JSON payload never prematurely close the
  outer `<script type="__bundler/template">` tag. `JSON.stringify` doesn't
  escape `/` by default — any edit that re-serializes the template must
  re-apply `.replace('</', '<\\u002F')` afterward, or the page silently
  breaks (the browser's HTML parser closes the script tag early).
- **Inline `style="... !important"` does not work in this app.** See the
  camp-review-box entries above. If a style needs to beat a global
  `!important` rule (several exist, e.g. `.input`), it needs a real
  stylesheet class with sufficient specificity, not an inline override.
- **"Deploying" means merging to `main`.** This repo is served live via
  GitHub Pages from `index.html` at the root — there's no separate deploy
  step. Anything merged is immediately what the user's real, in-use app
  shows. Non-trivial or ambiguous UI changes should be mocked up and
  confirmed before merging, not just before "shipping" in some other sense.
