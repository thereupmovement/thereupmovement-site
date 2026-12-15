# Maintaining the ReUp app

For whoever keeps thereupmovement.org, the volunteer page and the Team Hub running. You do not need
to be a developer for most of this. The plain-language, step-by-step version with links to every sheet
and folder is the **ReUp Hub - Fix-It Guide** Google Doc in the ReUp app folder in Drive; ask the
coordinator for access. This file is the technical companion to it.

**This is a living document.** The app is still being built. Every change to the app updates this
file, the Fix-It Guide, the ReUp Hub Admin Guide and the ReUp App Build-Out Plan in the same pass.

## How the app fits together

Three doors, three parts.

| Door | Address | Who |
|---|---|---|
| Community page | `/` (index.html) | The public |
| Volunteer page | `/volunteer/` | Each volunteer (email and password, or the link in their confirmation email) |
| Team Hub | `/hub/` | The team (personal link or email and password, plus a 4-number PIN per phone) |

| Part | Where | What it does |
|---|---|---|
| Pages | This repository, published by GitHub Pages to thereupmovement.org (see `CNAME`) | Everything people see |
| Server | Google Apps Script project "ReUp Hub" | Reads and writes the Sheets, sends email. The pages call it with `fetch` POST `{fn, args}`; `doPost` in Code.gs runs only functions listed on `API_` |
| Data | Google Sheets "ReUp Hub - Access and Data" and "ReUp — Volunteer Sign-Up (Events and Roster)", Drive folder "ReUp Hub uploads" | All records. There is no other database (a move to one is planned for January 2027) |

## This repository

- `index.html`: the community page. Shop items and photos are written in this file. Its dates come from the
  Hub Schedule and its Houston numbers from the Hub server (`?public=1`), so neither is edited here.
- `hub/index.html`: the Team Hub. One file. The app itself is inside `<script type="text/plain" id="app">`
  and runs only after the loader at the bottom of the file has checked the person's link and PIN.
- `hub/version.json` and `var BUILD` in `hub/index.html`: the Hub's build number (see below).
- `hub/sw.js`: keeps the Hub working with a weak signal. It never stores server responses.
- `volunteer/index.html`, `volunteer/reset.html`, `hub/reset.html`: the volunteer page and the two
  password set/reset pages.
- `404.html`: the "page isn't here" page GitHub Pages shows for any address that does not exist. Its links and
  images start with `/` because it can be shown from any folder.
- `assets/`: images. `plan-img/`: sample-data screenshots only.
- `.github/check-pages.js`: the automatic check (below).

Nothing in this repository is private. It is public on GitHub. **Never put a password, key, token,
email address, phone number, home address or any community guest's or volunteer's details here.**
All team data comes from the server, only to people signed in.

## Publishing a change

**Pages:** commit to `main`. GitHub Pages publishes about a minute later.

- Hub change: raise the build number in **both** `hub/version.json` and `var BUILD = "..."` in
  `hub/index.html`, to the same value (date and time, `YYYYMMDDHHMMSS`). Phones with the Hub already
  open check `version.json` every minute and reload when it changes. Without this, an open Hub keeps
  running the old version.
- Check in a real browser at phone width (390px) and desktop width (1280px), with no sideways
  scrolling. Every screen must work on both.

**Server:** edit in the Apps Script editor and save. **Saving does not publish.** Deploy, Manage
deployments, pencil icon, Version: New version, Deploy. Never "New deployment": that makes a new web
address, and the pages keep calling the old one (the address is the `API` constant near the top of each
page's script).

New server functions the pages call must be added to `API_` (see the end of Portal.gs or volunteer.gs
for the pattern). Portal.gs wraps every `API_` function that exists when it loads with the Hub PIN
check, except names in `TP_OPEN` (the public ones: volunteer page, sign-in). Files that load after
Portal.gs are not wrapped, so a Hub function added there must check the PIN itself, and a public one
should be added to `TP_OPEN` too (volunteer.gs does this).

The PIN check reads the **first argument as the person's key**, so every Hub call sends `KEY` first
(`run("fn", KEY, ...)`). If the server function itself doesn't need the key, its `API_` entry takes it and
drops it (see the `ci...` check-in entries in Code.gs). Never send someone's key to the page in a list:
the check-in roster uses row numbers for this reason.

**A new field on `boot`** (what the server tells the Hub about the person) must also be added to the
`window.BOOT = {...}` line in the loader at the bottom of `hub/index.html`. The loader copies only the
fields listed there, so anything else never reaches the app.

**Uploaded files** go to the "ReUp Hub uploads" folder and are shared, as viewers, with the task's
owners and helpers and the uploader (Leaders, for Goals), by the email on their Access row
(`shareUpload_` in Code.gs). `shareOldUploads` re-runs that for every file already on the Files tab.

**The numbers (households, people, goods, distributions):** nobody types them in. `liveStats_` in
Code.gs works them out from the records and caches them for 5 minutes; Hub Home (`liveImpact_`), the
Leadership tab (`liveLeaders_`, including the sentences under each goal) and the website
(`publicTotals_`, via `?public=1`) all read it. Sources:

- Households, people, ZIP codes: guest rows on "Form Responses 1" in the Needs sheet (the tablet form
  and the typed-in paper sign-ins), counted by the Event date column, plus the Hub's CheckIns tab.
- Household size at check-in (15 Dec 2026): Check in a guest needs a number or "Won't say" (sent as a blank size, so
  nobody is turned away). Enter from paper warns once about filled rows with no size before saving them. A blank size
  counts as 1 person and the rest of that home is only an internal estimate, so asking every time keeps people counts
  usable in applications. The printable sheet is `hub/sign-in-sheet.pdf` (made from a script outside the repository;
  remake it if the columns change), linked from Enter from paper.
  Counting starts at `COUNT_FROM` (2026-10-08).
- Volunteers: volunteer rows on the same sheet and the Hub's VolunteerHours tab, or the "Volunteers by
  event" tab of the Hub sheet when nobody checked them in.
- Goods given to families: LINE VALUE on the Item Log for rows with a "Date given out" this year.
- Q4 distributions: dates with `EVENT_MIN` (10) or more households, except `NOT_DISTRIBUTIONS`.

Run `checkNumbers` in the Apps Script editor to see every number each screen will show. The goal
targets and milestones stay hand-set in the Data tab (`impact`, `leaders`). The website's Belize City
figures are still written in `index.html` (`YEAR_TOTALS`).

**Logs:** every request writes its name, time taken and any error to Executions in the Apps Script
editor (`doPost` in Code.gs). Start there when a screen is slow or fails.

**Sign-in emails** (reset and setup links, team and volunteers) are limited to one per address per 30
minutes and 40 an hour in all (`mailOk_` in Code.gs). Sign-in failures give one message whether or not
the email has an account.

## The automatic check

`.github/workflows/check.yml` runs `.github/check-pages.js` on every change:

1. every inline script on every page is valid JavaScript (a syntax error blanks the whole page);
2. the Hub build number matches in both places;
3. a change to `hub/index.html` came with a new build number.

A red X next to a commit on GitHub means it failed; open it for a plain-language message. It flags a
problem, it does not stop publishing: the change is already live, so fix it or undo it. Run it yourself
before committing with `node .github/check-pages.js`.

## Undoing a change

- Pages: revert the commit on GitHub (`git revert <commit>` and push). Live again in about a minute.
- Server: Manage deployments, pencil, pick the last version that worked, Deploy. Instant, and nothing
  is deleted.
- Data: each Sheet's File, Version history.

## Ask a question (server version 64, 3 Nov 2026)

**Answers:** the "ReUp Answers" Google Doc (ReUp Drive folder). Each question is a Heading 2 with its answer under it;
a Heading 1 containing "Team only" starts the part volunteers do not see. `answers_` in Code.gs reads it (cached 10
minutes). The Hub's Ask screen and the volunteer page's Questions tab search it on the phone. To change an answer,
edit the doc.

**Where people ask:** the round Ask button on every Hub screen (except check-in) opens a panel over the screen, so
nobody loses their place; "All answers" in the panel opens the full Ask screen with the ReUp Answers list. Both share
one conversation (`askSend` in hub/index.html).

**AI answers (team only):** `askTeam_` in Code.gs sends the question, plus the text of the docs in `AI_DOCS` (ReUp
Answers, Message Guide, Admin Guide, Event Lead Guide, Fix-It Guide), to Google's free Gemini, and answers only from
them and from **live Hub data**. The Hub page builds that data (`hubContext` in hub/index.html) from what it has
already loaded for that person: the Schedule, impact, Work, volunteers, storage, request counts and applications.
So nobody's answer holds more than they can see, and it is the same data as the screens (no second report). Phone
numbers, emails and addresses are never included, community requests are counts only, and volunteers and applicants
are first name and last initial. `askWarm` loads Work, Volunteers, Operations and Applications (for the people who
can see them) when the panel opens, so the numbers are ready by the time they ask. The docs are kept in one zipped
copy for 15 minutes (cache `aidocs1`), so doc edits reach the AI within 15 minutes. Current Status is left out on purpose. The key is the Script Property `GEMINI_KEY`, never in code. On the free
tier Google may read what is sent, so the box tells the team never to type a community guest's details. Limit: 40
questions per person per hour.
- Model: picked once into the Script Property `GEMINI_MODEL`; delete it to pick again.
- When Google says the model is busy (503) or it takes over a minute, `aiAlts_` tries up to three other free "flash"
  models. The one that answers is remembered for 6 hours (cache `aigood`), and a busy main model is skipped for 10
  minutes (`aibusy`), so most answers take seconds.
- Answers use as little thinking as each model allows (`THINK` in `askTeam_`: minimal, then low, then none). The level
  that worked is remembered per model for 6 hours (cache `aithink:<model>`). With warm caches an answer takes about 3 seconds.
- Links in answers: the AI writes `[[kind:value|label]]` after anything the person can open, and the page turns each into
  a button (`aiHtml` and `askGo` in hub/index.html): a task, an event page, a date's volunteer list, a Work team board, a
  screen, Team chat or Announcements, a direct message to a teammate, or a form. The ids come from the live Hub data
  (`[task t12]`, `[event 2026-11-24]`), so it can only link what the person can see. The rule is in the `sys` text in
  `askTeam_`.
- Test from the editor with `checkAI`: it logs each doc's size, the models, and one test answer.
- If the docs disagree, the AI says so. That is a sign to fix the docs, not the code.

## Forms inside the app (3 Nov 2026)

Every Google Form ReUp uses opens as the app's own screen (`forms.js` at the repository root, used by the community
page and the Hub). The questions are read from the Google Form itself (`nfDef_` in Code.gs, cached 10 minutes), and
answers are submitted through that same Google Form with FormApp (`nfSubmit_`). So the response sheets, their columns,
the budget formulas and any form-submit triggers work exactly as before, and editing a Google Form changes the screen.
- The list of forms is `NFORMS` in Code.gs (short name and Google Form id; `open: true` means anyone can use it from
  the community page). The page side has the same ids in `IDS` in forms.js. Add a form in both places.
- Public: `formDef` / `formSend` (volunteer.gs, on `TP_OPEN`, 300 sends per form per hour, hidden robot box).
  Team: `formDefTeam` / `formSendTeam` (Code.gs, PIN-checked). The Hub opens a form when its Forms entry links to one
  of these Google Forms; "Check someone in" opens the Hub's own check-in screen instead.
- Direct links: thereupmovement.org/needs, /give and /story (folders that forward to `/?f=needs` and so on).
- Photo questions (Sort an item) cannot be filled by a script: the photo goes into the form's own photo folder
  ("Item photo (File responses)", id remembered in the Script Property `NF_PHOTO_sort`) and its link is written into
  the new row (`nfPhotoCell_`). Since 20 Nov 2026 a photo question takes up to 10 photos (as the Google Form did);
  the links go in the cell separated by ", ", the same format Google Forms writes, so the Item Log's photo columns
  read them unchanged.
- Sort an item is tuned for speed (20 Nov 2026, server version 79). Pickup ID is a dropdown, newest first, labeled by date
  and donor (`nfPickups_`): the Pickup Log plus Schedule pickups from the last 60 days that are not logged yet, with the ID
  made the usual way (RMA- for Role Models, BOL- for Bread of Life, the date, -01); "Not on the list" opens a box to
  type one. "Set aside for an event?" lists upcoming distributions (general stock by default) and the server writes the
  pick into the Item Log's SET ASIDE FOR EVENT column on the new row, the same label setAside writes. Subcategory shows
  only the ones under the picked category. After sending, the pickup, sorted by, location and event stay for the next
  item (on that phone, 12 hours, localStorage key `nfKeep_sort`). Quantity opens the number keypad.
- More speed (20 Nov 2026, next server version): `nfSortHelp_` reads the Item Log (cached 10 minutes) for the usual Unit
  and Condition (picked by default), storage locations used in the last 30 days (shown as buttons above the Location
  box) and the last 300 distinct item names (Item description suggests them; picking one fills its category,
  subcategory and unit). "Same as last item" copies everything but the count, expiry, notes and photos. Send no longer
  waits: the item joins a line that sends in the background (one at a time, retried on a weak signal); an item the
  server turns down shows at the top with "Put it back in the form". Photos are held in the page's memory only until
  sent, never saved on the phone.
- Quick mode (14 Dec 2026, page only, forms.js `?v=6`): when a name logged before is picked, or "Same as last item" is
  tapped, the form shrinks to the item name, Quantity, photos and any required question still blank (`shown()` and
  `quickNote()` in forms.js). The filled-in answers are listed in a box with "Change something", which shows the whole
  form again. Typing a name that is not on the list also shows the whole form. Nothing is sent differently.
- Label photo (15 Dec 2026, forms.js `?v=7`, `labelPhoto` set by the Hub for Sort an item only): the photo question asks
  for two photos of the same item, the front and its label (barcode, size or count). Sending a new item with fewer than
  two photos asks once for the label photo; Send again goes without it, because some items have no label. Quick mode and
  used items are not asked. Why: the label is what lets the price match find the exact item, and only exact matches can
  go in grant applications.
- Barcode box (15 Dec 2026, forms.js `?v=8`, Sort an item only): an optional Barcode box under the photos. Phones that
  can read barcodes (Chrome on Android) fill it from the photos; others type it. It is saved into the Notes answer as
  "Barcode: 012345678905", so the Google Form and Item Log columns do not change. Price check reads it and offers
  "Search the barcode, all stores". A free barcode database (UPCitemdb) was tried for prices and dropped: it did not
  know our test barcodes and its store prices were years old, so they do not count as live.
- Price check (15 Dec 2026, server version 83): Ops, Price check, shows one item at a time, highest value first,
  built live from the Item Log: rows whose Application use is comparable, not valued, I3 rate, holding figure or blank,
  new, not food rescue, not answered No. Rows of the same product are one item (same Amazon sticker code X00..., or the
  same name and unit). It shows the photos, what was read off the photo before, and up to three search buttons: Amazon
  for sticker items, the store named as exclusive in the notes (Macy's and others), the barcode, and Google Shopping.
  Why: goods priced against a similar item stay Estimated and can't go in grant applications. A Yes writes the price,
  the link, a dated "Exact price match" line and Application use = Yes onto every row of that item (pcSave in Code.gs);
  a No adds "Price check: no exact match found", so it leaves the list. Reuse is automatic: each time Price check opens,
  an item priced exactly in the last 30 days (PC_REUSE_DAYS) prices new rows of the same item and unit, with a line
  naming the row it came from. There is no timed trigger, so the web app needs no extra permission. Run `pcSelfTest`
  in the editor to check the list. The sheet "ReUp - 2026 Price Check (exact items)" was the first version and is no
  longer read.
- Price match in the Hub (paused 20 Nov 2026): Code.gs ends with `PM_RULES`, `pmAsk_`, `pmResult_`, `priceTest` and
  `pmDiag`. Nothing calls them; they only run when someone picks them in the editor, and they never write to the Item
  Log. They stopped because the free Google AI key cannot use Google Search (error 429), so it cannot find live prices.
  Search needs billing on the key (5,000 searches a month free, then paid). Until someone decides, prices still come
  from the price-match passes. The test results go to the Hub sheet tab "Price test" (empty for now).
- If a form uses a question type the app cannot show, or the server cannot be reached, the screen offers the Google
  Form instead. `checkForms` in the editor lists every form and flags anything it cannot show.

## Team applications (3 Nov 2026)

thereupmovement.org/apply (or `/?f=apply`) lists the open roles and takes applications. The roles are read from the
**ReUp Team Roles** Google Doc (`roles_` in Code.gs: Heading 2 = team, Heading 3 = role, then the "Openings" line and
one summary line); edit the doc to change them. `applySend_` writes to the Hub sheet tab **Applications**, emails the
Hub leaders and admins, and sends the applicant a thank-you. Leaders and Hub admins work the list in the Hub under
More, Applications (`appsList` / `appsSave`; statuses in `APP_STATUS`). Phone numbers and emails never go to anyone else.

Added later on 3 Nov 2026 (server version after 61):
- A role whose summary line in the doc starts "Opening soon" is listed but cannot be picked (the page leaves it out of
  the choices; `applySend_` refuses it too). Delete those two words in the doc when the role opens.
- The form asks Logistics Coordinator applicants whether they have a truck or van. The answer is saved at the top of
  Experience ("Truck or van: ..."), so there is no extra sheet column.
- Steps (`APP_STATUS`): New, Reached out, Orientation booked, Shadow event, On the team, Not a fit.
- Notes add up: each note is saved under the earlier ones with the date and who wrote it (`appsSave`). The cell keeps
  the newest 1,900 characters.
- An application still at New after 5 days shows "Waiting N days" in red in the Hub (`appWait` in hub/index.html).
- Open roles (server version 67): leaders and Hub admins change the roles from the Hub, under Applications, Open roles.
  `rolesGet` / `rolesSave` at the end of Code.gs write straight into the Team Roles doc: the number after "Openings:" and
  the summary line (with "Opening soon. " in front when the role is closed). Adding or removing a role is still done in
  the doc. If a save says the role was not found, someone renamed its heading in the doc; reload the list.

## When saves fail (3 Nov 2026)

`doPost` records every unexpected error (`errLog_` in Code.gs) on the Hub sheet tab **App errors**: when, which
request, who, and the error. Plain messages people are meant to see ("Add your name.") are not recorded, and what
people typed is never stored. Hub admins see the last two weeks at the top of More, Admin (the Problems card), and
`appErrorDigest` (run each morning by `dailyVolunteers`) emails them only when there is something new.

## Who approves receipts

Anyone with **Finance** in their Teams on the Access tab (a Hub admin sets it in Admin, People) approves receipts and
trips, with their PIN (`RC_TEAM` and `rcReviewer_` in Code.gs). No names are written in the code. They do it on the **Finance**
screen (More, Leadership and money; `loadFinance` and `drawReview` in hub/index.html), which also has a button to the
budget workbook (the link comes from the server, `rcAll_` `books`, so it is never in this public repository). Approvals
are no longer under Operations. On 3 Nov 2026 Finance
was added for Dasia and Janay, who approved receipts before.

## More, and server calls in the background

More is grouped (`MORE_GROUPS` in hub/index.html): Events and people, Supplies and forms, Leadership, then On this
device. Add a new screen to a group there. The Inbox checks for new messages every 5 seconds while it is open and
every 30 seconds otherwise (the badge), to keep server calls down.

## Fixes from the 3 Nov 2026 code review (server version 64)

- Volunteer password sign-in read its saved hash as "[object Object]", so it could never work (`volAuthRow_`). Fixed;
  anyone who asked for a set-password link before this needs to ask again. `vpAuthSendAllSetup` (no underscore now,
  so it shows in the Run menu) sends the invites.
- Check-in: if a check-in fails to save, its id is freed so the tablet's retry is saved (it was skipped as "already in").
- Every tab the app makes keeps 50 empty rows at the bottom (`tab_` calls `room_`), so no tab stops at row 1,000.
- The Updates tab is written under the lock, and Updates and Files are cached for 5 minutes (`logs1`, cleared on writes).
- Typed text that was not cleaned for the sheet (the count-change reason, "In Houston" on applications) now is.
- First and last sign-up dates compare as dates, not text.
- Removed code nothing used: Turnin.gs, Leadership.gs (`getLeadership`), `recentWorkDone_`, `aiLite_`. They are in
  the server's version history if ever needed.
- A person who signed in with email and password and lands on the PIN screen can tap "Sign in with your email instead".

## Writing past the end of a tab

Tabs fed by a Google Form (the Item Log, the volunteer Responses tab) end exactly at their last entry, and writing one
row past a tab's end fails. `room_(sheet, rows)` in Code.gs adds the missing rows first. Call it before any new
`getRange(sheet.getLastRow() + 1, ...)` write on a tab that could be full. (This is what broke "We got more of this"
on 3 Nov 2026.) When a save fails, the Hub now shows the server's reason after "That didn't save:".

## Lessons learned

Add one line whenever something goes wrong, so it does not happen twice.
- 3 Nov 2026: a server change passed every page test but broke every Work save ("next is not defined": a variable
  declared inside the lock's try block and used after it). The page tests use a stand-in server. After any server change,
  save one real task in the Hub before calling it done.
- 3 Nov 2026: two people (or two AI sessions) editing the Apps Script project at once overwrite each other; whoever saves
  last wins. One editor at a time, and reload the editor before changing anything.
- 3 Nov 2026: Deploy ships whatever is saved at that moment. Check what is saved before clicking it.
- 3 Nov 2026: after pulling someone else's Hub change, raise the build number again before pushing. Two changes with
  the same number fail the automatic check, and open phones do not reload until the number goes up.

## Things that break the app if changed by hand

- Sheet tab names and column order on the Hub and volunteer sheets: the server finds data by tab name
  and column position.
- The PIN, Password hash and Reset/setup columns on the Access tab: written by the server only.
- The deployment's web address (see above).
- On the Budget workbook's I2 Item Log: the headers Quantity, Notes, Total units, Line value, Handover and
  "Set aside for event". The Hub finds Item Log columns by these header words, so renaming one stops
  Inventory, Found more / Fix the count, and Set aside for an event.

## Set aside for an event (server version 51, 2 Nov 2026)

Optional. In Ops, Inventory, tap an item in storage and pick an upcoming distribution. `setAside` in Code.gs
writes only that row's "Set aside for event" cell (I2 column AB) and a dated line in its Notes. The label
is built by `eventLabel_` (for example "Sat Dec 12: Maternal Wellness event"); the page builds the same
label to show the choice. Totals per event, with the value usable in applications kept apart, are on the
I8 Event Goods tab of the Budget workbook; the Hub shows units and value per event from the same storage
list.


## Search everything logged, and new stock of a past item (server version 52, 2 Nov 2026)

The Inventory search covers the whole Item Log, not only what is in storage. `inventory_` sends `past`: one line per
product already given out (newest row wins; Belize count-only and damaged rows are left out). Tapping a past item
opens "We got more of this". `restock` in Code.gs copies that Item Log row to a new row at the bottom (same product,
price, photos and pricing notes), then sets the new count, location, pickup ID, expiry, timestamp and sorter, and marks
it Still in storage. The old row is not touched. It also writes one line on I6 Count Changes.
Its pickup list is the same one Sort an item shows (`nfPickups_`: the Pickup Log plus Schedule pickups from the last
60 days), sent with the Ops data as `pickList`, and `restock` accepts any pickup on that list (20 Nov 2026). Before
that it offered only pickups on the Pickup Log, so a pickup sorted without "Log a pickup" never appeared.

## Turning work in, and the simpler Work tab (server version 53, 2 Nov 2026)

Tasks have a fifth status, `review` ("Turned in"), in `WORK_STATUS` in Code.gs. The people on a task turn it in
with a file or a note; the person in its "Created by" column (col 9), or any leader, approves it (status `done`) or
sends it back (status `doing`, a note is required). While it waits, the person who turned it in can take it back
(`takeBack`). Someone who assigned a task to themselves, or a Hub admin, marks it done directly. `saveWork` enforces
this, and each step adds a line to the task's updates ("Turned in for review: ...", "Sent back: ...", "Approved").

On the page (hub/index.html): My work shows at most 5 tasks for now (stuck, late, or due within 7 days) as plain
cards (`wplain`), with the rest in folds. A task opens as 1. What to do, 2. Turn it in, 3. Updates; the review
block (`reviewHtml`) shows to whoever reviews it. Status buttons are only in the leaders' "more" fold. Cards on
the Teams view have no buttons. Overview (`overviewTop` and `overviewCards`, shared by Work and Leadership) shows
"Your numbers" picked from the person's role, then needs a decision or help, waiting for review, finished this week,
and Late by person. Event pages have a "For the team" section (`evTeamHTML`) that reads Volunteers and storage once
those have been opened. Nothing here is a separate server report.

## Hand-offs, tags and the Events screen (server version 56, 3 Nov 2026)

Anyone on the team can add a task (`saveWork` with no id); a teammate's task is theirs unless they name someone,
and only leaders can make one leaders-only. When a task is created for someone else, they get an Inbox message.
On the task page: "What's next, and who does it?" makes a follow-up task for a teammate (with the files as links and
the note) when the task is turned in or marked done; "Pass this task to someone" sends `handTo`, which moves the same
task to them with a note. `@Name` in an update (`workUpdate`) messages that person. All notices go through
`workNotice_`, which posts a direct message from the person acting and sends the usual email.
Events is its own screen (`drawEvents`, under More), in three parts: Coming up (the team's dashboard), On the day
(what used to be the Event day tab; `go("eventday")` still lands there), and Past. People without Work see On the day
and Past only. It opens on On the day when a distribution is today. Hub admins change any date with Add a date (Schedule tab) or
Change this date (on the date's page), both through `schedEdit`. Past results come from `liveStats_().recent`,
passed on as `impact.recent`.

## Recap, "How did it end?", and the Later fold (3 Nov 2026)

All on the page (hub/index.html), from the same Work data; no server change.
- **Work, Recap** (`drawRecap`, `recapItems`): pick Today, Yesterday or Last 7 days and a person (or Everyone). Each task
  they touched shows with their own words, grouped: Plan changed or still waiting, Stuck, Finished, Worked on, New tasks.
  A finished task counts as "plan changed or still waiting" when its note starts with "Moved to", "Plan changed" or
  "Not needed", or uses words like moved, decided, keep, instead, until, waiting. "Copy this recap" copies it as text.
  Ask reads the same list (the "WHAT PEOPLE DID ON WORK" part of `hubContext`), so "What did Walter do today?" works.
- **How did it end?** (`WEND`): when someone marks their own task done they pick Done as planned, Moved to a new date
  (the task stays open with the new due date and a "Moved to ..." update), Plan changed (a note is required; the
  "What's next" box opens) or Not needed. Turning work in for review is unchanged.
- **Task history** (`wHistory`): the automatic lines (`WSYS`: status, owners, due dates, team) fold into one small grey
  line; people's own words show as before.
- **Later fold** (`wNotYet`, `wShowsOn`): a task not started and due more than 3 weeks away sits in "Coming later" on My
  work and shows up by itself 3 weeks before it is due. A "Shows up on" date set by a leader still wins.

## Projects with steps (server version after 67, 3 Nov 2026)

Ideas taken from Basecamp (steps on a card), Asana ("waiting on" plus a message when it is your turn) and ClickUp
(later steps move with an earlier one). No code was copied from any tool.
- A project is an ordinary Work task with steps. Each step is its own task, with two Work tab columns: **Project** (the
  parent task's id) and **Step** (its place in the order; decimals put a step between two, and two steps with the same
  number run side by side). One level only: a step is never itself a project.
- `saveWork` (Code.gs) accepts `project` and `step`. When a step is marked done (or approved), the next unfinished
  step's owner gets an Inbox message with the last note; after the last step, the project's owner does. When a step's
  due date moves, the later unfinished steps move by the same number of days.
- On the page: `wSteps`, `wWaitOn`, `wProgress`, `wStepLine`. A step that waits on an earlier one is in "Waiting on
  someone else's step" on My work, not in Now. The task page shows the steps in order with "Add a step"; a step shows
  its project and what comes next. "What's next, and who does it?" on a step adds a step right after it. Leaders can
  put an existing task into a project under "Owner, due date and more". Ask sees every open project's steps.
- A step someone else is waiting on goes to the top of its owner's My work (`wBlocks`). Projects show a progress bar
  (`wBar`). Anyone on a task can snooze it with "Not until" (the Opens on column; leaders could already set it).
- Reminders: `workReminders` in Code.gs, run every morning by `dailyVolunteers`, emails each person once about their
  tasks due in 2 days (steps still waiting on an earlier step are left out).
- Event checklist (7 Nov 2026): the Hub has no event templates on purpose. Tasks whose ID starts with "w-auto-" are
  written to the Work tab by a scheduled helper that runs outside this repository and Apps Script (ask Dasia where it
  lives). From the Schedule it makes the event lead, host, volunteers, pre-event meeting, pickup booking, hours,
  announcement, storage count and recap tasks. To change the checklist, change that helper's rules, not the Hub.
- Families waiting (8 Nov 2026, server, `familyNudge` in Code.gs, run each morning from `workReminders`): for each
  needs request still New or Reached out after 3 days, one email to whoever reached out (or the Ops team if nobody
  has): how long the family has waited, what they asked for, and what in the Item Log could go to them, including
  items set aside for an event (Dasia: families come first). No guest names or phones in the email. It stops when the
  request is marked Filled or Closed. `NUDGE_MATCH_` maps each need to Item Log categories. To see what would go out
  without sending anything, run `familyNudgePreview` in the editor and read the log. Time-driven triggers run the
  saved code, so this needs no deployment.
- Volunteers list speed (8 Nov 2026, server): building it (`volBuild_`) reads two spreadsheets and took about 7 seconds.
  `volData_` now builds it and keeps a copy in the script cache for 2 minutes ('vold1'); `getVolunteers` uses the copy
  (`volCached_`) unless the event sync just ran. Every save that returns the list builds it fresh, so the Hub never shows
  its own save as missing. A sign-up from the public page can take up to 2 minutes to show in the Hub.
- Who reviews turn-ins is the task's "Created by" (Work sheet, column I). On 7 Nov 2026 Dasia split the open tasks
  she had set up for others: Media, merch, volunteer handbook and orientation slides, the old-volunteers email and
  the quiz review stay with Dasia; Kyana's volunteer recruiting goes to Charles; Charles's and Janay's work goes to
  Walter; Walter's own tasks are Created by Walter, so he marks them done. To change one reviewer, edit that cell.
- Notes on a task, from 7 Nov 2026: whatever someone posts under Updates goes as an Inbox message (and email) to
  everyone else on the task, owners, helpers and whoever assigned it (`workUpdate`, `onIt`), not only to people
  tagged with @. Before this, a question like "Where are the questions?" reached nobody unless it had an @name.
  The task sheet says under the box who will get the note.
- Turning in, from 3 Nov 2026 (build 20261104100000, server version after 71): everyone, leaders too, turns in a
  task someone else gave them ("Turn it in", status Turned in). Whoever assigned it gets an Inbox message and email,
  and approves it or sends it back. Any leader who is not on the task can approve it too; nobody approves their own.
  "Mark it done" is only for tasks you made yourself, tasks with no Created by, and tasks the Hub made (Created by
  "Hub"). In saveWork, `reviews` and the "gets turned in" check carry this rule. When an approved task is a project
  step, the next-step message names the owner who did it, not the approver (`doer`).
- Where projects show (build 20261104090000): "Your projects" on My work (`wProjects`, `wInProj`: you own it, made it,
  or have a step in it), never in a fold; and a Projects card on the Overview with every open project. On the
  Overview, every "Your numbers" tile that has somewhere to go can be tapped, even at 0.

## Training: the Team Study Guide modules and the quarterly quiz (server versions 75 and 76, 12 Nov 2026)

Everyone with a Work link sees **Training** under More. It shows the Team Study Guide and a 30-question quiz; 24 right
(80%) passes. Both come from private Google Docs in the ReUp app folder, never from this repository, because the guide is
internal and the quiz answers must stay hidden:

- The guide is read from the "Team Study Guide" doc (`STUDY_DOC` in Code.gs, `studyGuide_`). Each heading becomes a
  section that opens with a tap. Edit the doc and the Hub shows the change within 10 minutes.
- The questions come from the "Quiz Bank" doc (`QUIZ_DOC`, `quizBank_`). Keep its pattern exactly or a question is
  skipped: a line like `H01 (Topic) The question`, four lines `A.` to `D.`, then `Answer: B`. Letters H, M, L, P, N, E
  and R are the core team quiz; V is the volunteer quiz (not used on this screen yet).
- `quizStart` picks 30 questions spread across the topics, avoids the person's last set where it can, shuffles the
  choices and remembers the right answers on the server for 2 hours. The page never receives the answers.
  `quizSubmit` grades, and adds a row to the **Quiz** tab in the Hub sheet (who, quarter, score, passed, topics to
  reread, which questions). After a try that didn't pass, the next try opens the next day.
- Leaders see where everyone stands this quarter (`getTraining`, best try per person).
- To change the pass mark or the length, change `QUIZ_N` in Code.gs (the pass mark is 80% of it), save and deploy.
- Modules (server version 76, 12 Nov 2026): each numbered section of the guide ("1. Who we are") is a module. They
  open in order. After reading one, the person answers 3 questions on it (`modStart`, `modSubmit`; `MOD_N`, `MOD_PASS`)
  and sees the right answers; 2 right finishes it and logs a "Module <n>" row on the Quiz tab. The final quiz
  (`quizStart`) opens only once every module is done this quarter. Which questions go with which module is `MOD_Q`
  in Code.gs: a Quiz Bank topic name, a list of question codes, or `vol` for the volunteer questions. If you add a
  numbered section to the guide, add its number to `MOD_Q` too, or its check has no questions.
- Quarterly task: the scheduled "ReUp Hub task maker" (rule R22) gives every active team member, Dasia and Walter
  included, a "Do this quarter's training" task due 42 days into the quarter, and closes it when the Quiz tab shows
  they passed the final.

## Group sign-up (server version 59, 3 Nov 2026)

The volunteer form asks "Who is coming?". A group leader adds the group's name and how many people in all. They do
orientation for the group and answer the standards and photo questions for it, but agree to the liability release only
for themselves. Their sign-up saves as usual, then `grpSave_` (volunteer.gs) adds a row to the Hub sheet's **Groups**
tab and returns the group's link, `thereupmovement.org/?group=CODE`. Each person in the group opens that link
(`grpGet`, `grpJoin`, public, on `TP_OPEN`) and agrees to the release themselves; a parent or guardian agrees for anyone
under 18. Those agreements go on the **Group members** tab. In the Hub (`grpForHub_`, added to `volData_` in Code.gs),
the leader's row counts as the whole group toward volunteers needed (`vHeads` in hub/index.html), and shows
"Release needed" until everyone has agreed, with a button to copy the group's link again.
Not built yet: a group asking for its own service day, and the group on the leader's volunteer page.

## Removed: Events.gs (12 Nov 2026)

An unfinished server file, Events.gs (volunteer goals per role, three sign-up reminder emails, a short-handed scan),
was in the Apps Script project but never switched on and had no screens. Everything it did already works another way:
volunteer goals per date on the Volunteers screen, the short-handed alert, and reminder emails from the volunteer
sheet's own Reminders script. Turning it on would have sent volunteers double reminders, so it was deleted. If the
per-role goals idea comes back, its code is still in server versions 75 and 76 (Project History in the editor).

## Event wrap-up (20 Nov 2026)

Tapping a past event under Events, Past opens a wrap-up sheet (`evPastOpen` in hub/index.html), no server
change. Four of the six fields the Event Lead Guide asks for are already live and shown straight from the
same numbers Home uses (`IMPACT.recent`, from `liveStats_`) and the Schedule: date, location, households
served, and volunteer hours. The other two, what went out and partners present, have nothing live to read
from yet (there is no record of what actually left storage per event, only pre-event "set aside"), so the
lead posts them as a note on one of that event's own Work tasks (`evPastTasks` matches tasks by title the
same way `evTasks` does for upcoming events, but also matches tasks already marked done) using the Updates
every task already has (`workUpdate`) -- not a new place nobody else sees. Also on the sheet: the 8-shot
photo checklist as tickable boxes (kept on that phone only, in `localStorage`, so it resets on someone
else's phone) and a "Copy the thank-you message" / "Copy phone numbers" pair for whoever volunteered that
date, built the same way as the pre-event reminder text.

Still missing, so still worth building later: a real record of what left storage per event (a packing
list with packed counts), which would let "What went out" fill in on its own the way households served
does; and a shared (not per-phone) place for the photo checklist, if that turns out to matter once more
than one phone is on photos at an event.

## Open handoff work

- Move ownership of the Sheets, uploads folder and Apps Script project to ReUp's own Google account
  once its mailbox works, and redeploy from there.
- Move the server code into a private repository so it has history like the pages. Move the secret
  written in Portal.gs into Script Properties first.
- Name a second maintainer.
- Database move, planned for January 2027.
