# Hazel Work Dashboard: versions

Each version lists the dashboard's features as of that version. The newest version is first. The version number is `VERSION` in [`dashboard/update.py`](dashboard/update.py), and the page shows it in its History line.

## Unreleased

Changes since 0.0.4, for the next version.

- **A "Bigger picture" lead on tickets** (2026-12-09, Matthew: "each ticket leads with notes about how our current tickets relate to a deeper design exploration"; "in a way that the reader can understand"). A ticket's `lead` in data.json shows first, in a marked box, wherever its full text is shown: the ticket list, the current-ticket box and the closed pages. Every queued ticket has one, pointing to the hub, ^ticket(1005).

## 0.0.4 (2026-10-23)

Released at Matthew's word (2026-10-23: "Please release a new dashboard version with all unreleased features --- later, in about an hour"), ^ticket(575).

- **Each closed ticket says which model and effort did its work** (Matthew, 2026-10-21: "what model and effort level was being used? ... some average for each would be enough"): `log_messages.py` reads each reply's model and effort from the session transcripts and `close_ticket.py` keeps their shares; a closed ticket shows them, 🧠 for Claude's replies and 🤖 for workflow agents' work.
- **A PR's hover card names the branch it targets** (^ticket(478)): `dev`, or another branch, said plainly.
- **A filter for the next meeting's tickets:** a "meeting <date>" chip in both filter bars, for the tickets tagged for the meeting in `data.json`'s `next_meeting`.
- Fixed (^ticket(487), Matthew: "the 'blocked on Matthew' list seems inaccurate -- it has tickets with no such tag"): the queue's categories sort to its end, so 🪷 Blocked on Matthew lists only the tickets tagged so.
- **The work notes as a gallery** (^ticket(182)): matthewhammer.org/hazel/work-notes/, a card per note, newest first, with its summary, next steps and a picture drawn for it (`notes_gallery.py`, `gallery_art.py`).
- **Short port links** (Matthew, 2026-10-23: "these links are too long"): in Localhost ports and the outline's Local URLs, only `localhost:NNNN` is a link; what it serves follows in plain, muted text.
- **Special minutes** (Matthew, 2026-10-20: "everytime I have to remind you to 'keep going' please log in the dashboard as 'special minutes'"): a section under the Work Queue, and its line in the outline, lists each time he had to remind Claude to keep working: when, his words, what Claude had stopped on, and the minutes it sat idle, with the count and the total. `data.json`'s `special_minutes` holds them; `~/localhost-index/special_minutes.py` logs one.
- **How long Claude's replies take to read, or to hear** (Matthew, 2026-10-20, ^ticket(489): "log how long the average reading time is for each thing you print, and assume that I am reading or listening to it"; "I want that in the dashboard data, for all time"): each reply in a ticket's log has its words and the seconds to read it (238 words a minute) or hear it (160); a closed ticket's metrics add the total and the average per reply; and data.json's `reading` tallies every reply in every session transcript, by day, as far back as the transcripts go (2026-08-27), shown under the page's opening notes with today's figures.
- **The history grows by real changes only** (Matthew, 2026-10-19, ^ticket(428): "re-org of dashboard repo so that it scales locally as a checked out copy, and in GH, over time"). Measured that evening: packed, the repository grew ~2.9 MB a day (633 commits on 10-18), most of it full copies of the closed page and data.json (1.1 MB each), which git makes again every ~50 versions of a file; the closed page had been rewritten on 22 of 31 publishes that closed nothing (its version meta, its own Updated time, the hover cards' scripts), and every change to an open ticket copied the 1 MB of closed ones. Now a publish is one commit (it was up to three); the closed page is kept when a ticket closes or a closed one changes; the page when its data changes, or at most hourly otherwise; the data as `dashboard-data/data.json` (all but the closed tickets) and a file per month of closed tickets, `dashboard-data/closed/<YYYY-MM>.json`, so a closing rewrites only its month (`dashboard/data_whole.py` joins them); and `versions.html` is made on every run from the last 30 days of git log but no longer committed. The public copy the same (`site_publish.py`): a page goes up to the homepage's repository only when more than its version meta, its Updated time and the hover cards' scripts changed, and an unchanged page keeps its file in the commit (on 10-18, 121 commits there rewrote both pages; the dashboard's folder held ~111 MB of that repository's packs after four days, and GitHub put the repository at 764 MB, most of it the music). So the public closed page's hover cards are as of the last closing. And a page carries only the tickets it names in its hover cards (they were all 202 KB of them, in every page, growing with every ticket made): the page went from 353 KB to 179 KB; a chip for a ticket the page does not carry, as the nav bar's, reads the data live. **The closed page by month**: from 2026-11-01 the closed page (`closed.html`) holds the month's closings, and each earlier month has a page of its own, `closed-2026-10.html` and on, which stops changing when its month is over (the closed page had reached 1.1 MB and grew ~120 KB a day; tried as November, the month's page was 35 KB beside October's 1.1 MB). Each closed page lists the months, with how many each holds; links go to the right month's page; and a link made before a month moved, `closed.html#ticket-N`, finds its page through `closed-where.json`. The closed tickets' full records left `dashboard-data/data.json` for files by month, and it keeps each closed ticket as its hover card's summary, since the published reports' and notes' cards read that file: for 11 minutes that evening (20:01 to 20:12) it had none, and their cards for closed tickets said "Not on the dashboard".
- **The history is the page's own git log** (Matthew, 2026-10-19, ^ticket(417): "no prior snapshots are kept as separate files, but only as part of the git history"): the dashboard and its closed page are one file each in `dashboard-snapshots/`, each change a commit, listed in `versions.html`; the History line links that list (the public page, GitHub's history of the file). The 1,830 dated files (341 MB on the laptop) left the tree and stay in history.
- **Hazel reports** (Matthew, 2026-10-19, ^ticket(410): "'hazel performance analysis' becomes 'hazel reports'"): the series' new name and address, https://matthewhammer.org/hazel/reports/ (the old /hazel/performance-analysis/ addresses forward). The outline's link reads "Hazel reports", and every ^report(N) links the new address.
- **"Next meeting agenda, WIP" in the outline** (Matthew, 2026-10-19: "put the 'next meeting agenda, WIP' link into the nav bar ... near the top", to share with Cyrus): the first of the outline's links, beside the page and in the nav bar, opens the agenda for the next meeting, a report of the performance analysis series kept up to date until the meeting (first: ^report(20), with Cyrus on 2026-10-21). `next_meeting` in `data.json` names it: `{report, with, date}`; the link's tooltip says with whom and when.
- Fixed (2026-10-19, ^ticket(409), Matthew's bug report): a hover card on a link in the nav bar (a ticket in the Work Queue, say) opened underneath the bar, its left part hidden. The cards were at z-index 40 and nav.js draws the bar at 2147483000 and up; the cards now open above it.
- **An "operations" chip** (Matthew, 2026-10-19, with ^ticket(397)): a fifth thing a ticket can be about, beside hazel, dress-up, performance and dashboard: the machines and services the work runs on, such as the work laptop's battery. Orange, in both themes, with its own button in the filter bars; a ticket gets it from "operations" in its area, or from `chips`.
- **The outline's lists fold, and sit indented under their headings** (Matthew, 2026-10-19, ^ticket(390): "add indentation to: local ports served list, work queue, full backlog"; "work queue and local ports list are open by default, but can be collapsed with those triangles"; "full backlog is collapsed by default, but can be expanded"): Local URLs, the Work Queue and the Full Backlog are groups, each with a ▾/▸ triangle before its heading and its entries indented under it, beside the page and in the nav bar alike; Local URLs and the Work Queue start open, the Full Backlog folded; this browser keeps each reader's choice (`dash-grp-local`, `dash-grp-queue`, `dash-grp-backlog`).
- **Published at matthewhammer.org/hazel/dashboard/** (Matthew's, 2026-10-16, ^ticket(181)): the public copy moved from this repository's root (matthewhammer.org/hazel-work-notes/) into the homepage's repository, and every link with it. `dashboard/site_publish.py` makes it and commits it to the homepage's master by git's plumbing, at most once every ten minutes, since that site's Pages build takes about two; a change inside the ten minutes waits, and `publish.py` sends it when they end. The old addresses, this repository's root and /hazel/work-dashboard/, redirect to the new one, `#ticket-N` and all.
- **The outline can be hidden and resized** (Matthew, 2026-10-16): beside the page, « at its top right hides it and » brings it back, for reading the tables at full width; dragging its right edge makes it wider or narrower (double-click: as it was). This browser keeps both (`dash-outline-collapsed`, `dash-outline-w`).
- **The Work Queue's ticket column wraps** (Matthew, 2026-10-16): it had grown too wide with its chips (🌙 long run, 🪷 blocked on Matthew, current) side by side; now they wrap, one to a line, under the ticket, and the description has the room.
- **What a ticket is about, as chips, and a filter for each** (Matthew, 2026-10-17, ^ticket(190)): hazel, dress-up, performance, dashboard, on each ticket in the work queue and the backlog, from its area (or `chips` in `data.json`); a bar of them over each table shows only the tickets about the chips pressed (any of them; "all" or none, every ticket), and this browser keeps each table's choice (`dash-about-queue`, `dash-about-backlog`). The hazel and dress-up chips are solid and bright, in black (^ticket(196)); a ticket's `chips` add to those its area gives (16 to 19 and 102 carry hazel).
- **The outline lists the local URLs, and links Messed Up Dress Up** (Matthew, 2026-10-18, ^ticket(292)): just before the current ticket, "Local URLs" lists every link in the last column of Localhost ports, each URL once, so a local server is one click away; and near the outline's top, "Messed Up Dress Up" opens its page, matthewhammer.org/hazel/dress-up/.
- Fixed (2026-10-18): the outline's "Performance reports" opened http://localhost:8131/series/, which is no longer served; it opens the published series, matthewhammer.org/hazel/performance-analysis/.
- **🌙 Long runs** (Matthew's, 2026-10-15, ^ticket(114)): a ticket can carry tags (`tags` in `data.json`), and "long run" marks one to do while Matthew is away from the keyboard (archive renders, big sweeps). It shows as a 🌙 chip on the ticket's row, in the current ticket's box and in the queue, a 🌙 before it in the outline, and the long runs at the end of the queue sit together under a line of their own.
- **🪷 Blocked on Matthew** (Matthew's, 2026-10-15, ^ticket(115); the lotus his pick, "pur-fect"): a second tag, for a ticket waiting on his response. A teal 🪷 chip, and a category of its own at the very end of the queue, after the long runs (`QUEUE_GROUPS` in `update.py` says the categories and their order).
- **Each ticket's metrics** (Matthew's, 2026-10-15): when it opened and closed, to the minute; the messages about it, his and Claude's, with their lengths and which put him a question; and on closing, the minutes it was open, the minutes of work when timed, his messages, the questions to him, the characters (and tokens) exchanged, and the minutes spent together. The closed tickets' page shows them in a line under each outcome. The rules are in `agent-instructions.md`.
- **Closing a ticket by script:** `dashboard/close_ticket.py <id> <status> <outcome> [--work-minutes M]` moves a ticket from `tickets` to `closed_tickets` with its status, outcome and closing time, computes its metrics from its log (and its timed work, when it has some), takes it out of the queue, and, if it was current, makes the queue's front current. In use since 2026-10-15, through the `~/localhost-index/close_ticket.py` symlink; in the repository since 2026-10-16.
- Fixed (2026-10-18): closing the current ticket with `close_ticket.py` made the queue's next ticket current but left the closed one's start time and note on it, and `now.py` then kept them. Now the next ticket (the first not blocked on Matthew) is current as of the closing, with a note naming the ticket that closed.
- **Our numbers in our own syntax:** a ticket is `^ticket(N)` and a report of the performance analysis series is `^report(N)` (Matthew's, 2026-10-14): in `data.json`, on the page and in chat, with no leading zeros, so numbers can grow into the thousands without passing for a PR. Shown in monospace, `^ticket(` / `^report(` and `)` in bold, each a link; the old `#45` and "issue 013" in a text still read the same way. The series' items are now **reports**: "issue" is GitHub's word.
- **Hover cards:** every GitHub PR or issue number is a link with a card on hover or focus, asked of GitHub live (title, state, author, dates, comments; `prlinks.py`), with what GitHub said at the last publish as the fallback; every `^ticket` link has a card from the tickets carried in the page (area, status, its first line), and every `^report` link a card read live from the report's page (title, date, opening; `refcards.py`).
- **Working notes made like the rest:** `dashboard/notes_page.py` gives a notes page the same chips, links and cards, and its Next steps a link and "copy link" / "copy for a ticket" chips.
- Fixed: "issue 010" and later did not link (only 001 to 009 did).
- **A link to the reports, first in the outline:** "Performance reports" opens the performance analysis series, and the series index links back (Matthew's, 2026-10-14). Local pages link local pages (http://localhost:8000/ and http://localhost:8131/series/); the published dashboard and the published series link each other.
- **Its repository, linked both ways:** the outline's "On GitHub" opens matthewhammer/hazel-work-notes, and the repository's new README links the dashboard's address, http://matthewhammer.org/hazel/work-dashboard/, first.

- **The page keeps itself current:** every 90 seconds while it is open and in view, and as soon as its tab comes back into view, the page fetches itself and reloads if it changed, keeping its scroll position and any `#ticket-N`. Each page carries a version (`<meta name="dashboard-version">`, a hash of the page without its Updated line). The current ticket's elapsed time is now filled in only by the browser, so the page does not change, and is not snapshotted or republished, just because time passed.
- **Published, publicly:** the repository is public, and `log_notes.py` writes a copy of the page and of the closed tickets to its root whenever either changes, which its Pages site serves at http://matthewhammer.org/hazel-work-notes/ (http://matthewhammer.org/hazel/work-dashboard/ redirects there, and the homepage's Hazel menu has a "work-dashboard" chip). The copy says what it is, links the history on GitHub instead of on localhost, and is marked noindex: findable by its link, not by search. The History line says so.
- **A theme switch:** a button, top right, on the page and on the closed tickets, cycles Auto / Light / Dark. Auto follows the system; a choice is remembered by the browser for the site (localStorage `theme`), so the published copy and http://localhost:8000/ each keep their own. It is the same switch as on the performance analysis series and matthewhammer.org/hazel/.
- **A work queue, and the backlog:** a short, ordered list of the tickets we mean to do next, **Work Queue (Active Tickets)**, right after the current ticket (`queue` in `data.json`, front first), each a line linking to its row; the Tickets section is now **Full Backlog (All Tickets)**, every open ticket, a ticket in the queue marked with a "queued" chip, the status beside "current" (one ticket is current; the others in line are queued). The outline lists both. Old `#tickets` links land on the backlog.
- **Published within a minute of a change:** cron runs `dashboard/publish.py` every minute. It republishes as soon as `data.json` differs from what was last published (a ticket made current or closed, ✋❔ raised or lowered, a note, a port), and on the quarter hour for PR status and deploys, which come from GitHub. Before, everything waited for the quarter hour unless the agent remembered to run the scripts by hand. A lock keeps a by-hand run (`publish.py --now`) and cron from colliding, and `update.log` says why each run ran.
- **Waiting on Matthew, at a glance:** when the current ticket waits on him (`current_waiting` in `data.json`, `true` or a line saying what for), a raised hand and a question mark, ✋❔, in a bold, high-contrast rounded box, follow the current ticket's heading, its row in the Tickets table and its outline entry, and lead the page's title, so a browser tab shows it without being opened. The line, if any, is the badge's tooltip.

## 0.0.3 (2026-10-13)

Everything in 0.0.2, plus:

- **The history is organized by date:** the snapshots now live in `dashboard-snapshots/<YYYY>/<MM>/<DD>/`, a folder for each year, month and day, instead of one folder per day at the top of the repository. Their names are unchanged, and `git mv` kept their history. The page's History line links there.
- **The agent instructions say what this repository is for:** our working record, for the two of us. The performance analysis series is separate, written for outside readers, in its own repository.
- **Tickets, not next steps:** our own numbered items are now called tickets, so they are not confused with GitHub issues. The section is "Tickets", each row's anchor is `#ticket-N` (with a "copy link" button), and old `#next-N` links still find their ticket. In `data.json`: `tickets` and `next_ticket`, in place of `next_steps` and `next_id`.
- **The current ticket, first on the page:** when there is one (`current_ticket`), a first section shows it in full, with a line on what is next on it (`current_note`). Its row in the Tickets table is marked "current", and the outline lists it first.
- **The current ticket's clock:** the section says when we started the ticket (`current_since`) in Mountain Time, and the time elapsed since, which the browser keeps up to date between regenerations. The page's "Updated" time is Mountain Time too.
- **Closed tickets have a page:** http://localhost:8000/closed.html, newest first. Each row gives the status (done, not needed, dropped or superseded), the date it closed, what came of it (with a link to where), and its text as it last read. Closing a ticket moves it to `closed_tickets` in `data.json`; nothing is deleted. A `#N` reference links to a ticket wherever it is, and a link to a closed ticket's old anchor lands on its row there. The nine tickets closed before this (#1, #3, #6, #8, #9, #11, #20, #21, #26) were reconstructed from the snapshots.
- **`data.json` has a history:** `log_notes.py` also copies it to `dashboard-data/data.json` and commits it whenever it changes, since the closed tickets live only there.

## 0.0.2 (2026-10-12)

Everything in 0.0.1, plus:

- **Repositories we deploy:** a new section after "Other PRs we are tracking", for the repositories that deploy on a push to a branch, with no PRs. The first is matthewhammer/kids-choice-games. Each row gives:
  - the repository and branch;
  - the branch's latest commit, with its message and date;
  - each project's version, the newest `## X.Y.Z (date)` heading of its `VERSIONS.md`, linked to that file;
  - whether GitHub Pages has deployed that very commit ("✓ deployed", "… not yet" with the commit that is live, "… building", or "✗ build failed"), with links to where it is live and served locally;
  - the repository's open PRs, if any, and a note.
- The table keeps a readable width and scrolls sideways on a narrow screen.

## 0.0.1 (2026-10-12)

The dashboard as it was when it got its first version number, built from 2026-09-28 to 2026-10-12.

### The page

- One page, at http://localhost:8000/, titled **Hazel Work Dashboard**.
- An outline at the side lists the sections and every next step by its number, and marks where you are as you scroll. On a wide window it stays fixed at the left. On a narrow one it sits at the top, behind a button.
- Four sections, in order:
  1. **Localhost ports:** what is served where. One row per PR or project: the repository, the branch (and the branch it merges into), and localhost links, with deep links such as `?slide=...`. A row with nothing served says "not served".
  2. **Other PRs we are tracking:** the PRs that are not about performance, with a note on each.
  3. **Performance Analysis and Improvement:** the PRs against hazelgrove/hazel#2609, and the integration PRs (#2635, #2597) that carry their fixes.
  4. **Next steps:** our own numbered issues.
- Each PR row gives its status from GitHub: title, state, CI, review, whether it merges cleanly, and the date of its last update.
- Tables keep their column widths, wrap long text and code, and scroll sideways on their own on a narrow screen, never the whole page.

### Next steps

- Each step has a number, `#N`, which is never reused. A done step leaves the list, and its number is retired. A parked step stays, marked PARKED.
- Each step has its area, the date it was added, the step, and where it came from.
- Each step's row has an anchor, `#next-N`, and a **copy link** button that copies the page's address with that anchor. The step a link points to is highlighted.

### Links

References are written plainly in `data.json`, and the page links them the same way everywhere:

- "issue 00N" links to that issue of the performance analysis series: the public page once it is published, the local draft until then. Links to a local draft switch to the public page when it is published.
- `#NNNN` (four digits) links to that hazelgrove/hazel issue or PR.
- `#N` (one to three digits) links to that next step while it is listed.
- A 10-character commit id links to that commit.
- Text already inside a link is left alone.

### How it is made

- `data.json` (in `~/localhost-index`) holds what only we know: the ports, the PRs we track, the notes and the next steps. `update.py` reads it, asks GitHub (`gh`) about each PR, and writes the page.
- The page is written whole or not at all: if GitHub can't be reached, the last good page stays.
- Cron runs `update.py` every 15 minutes.

### History

- `log_notes.py` runs after each update and saves the page, exactly as served, to this repository: `<YYYY-MM-DD>/<YYYY-MM-DD>T<HHMM><+-hhmm>.html`, one folder per day, each name carrying its full date and time zone.
- A page that changed only in its "Updated" line is not saved.
- Each snapshot is committed and pushed to `matthewhammer/hazel-work-notes` (private). A push that fails is retried on the next run.
- The page links its history, browsable at http://localhost:8000/notes/, and this repository.
- [`agent-instructions.md`](agent-instructions.md) describes how we work with the dashboard.
