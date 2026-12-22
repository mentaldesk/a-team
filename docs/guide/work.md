# Work

Everything waiting on you, across every team. `Ctrl+G W` opens it and `Ctrl+G O` goes to
[Overseer](overseer.md). The app opens in whichever area you were in last, and on Work the first time.

Anything whose next move is yours is here, in Triage, Pitches, Blocked or Review. Nothing waits on
you anywhere else.

Work's title says whether the queue is shrinking, how much you've accepted, and how much of your
time it took, across every team:

```
Work · 7 waiting on you (12 a week ago) · 23 accepted in 7 days · 3h 10m of yours · 7.3 per hour
```

*Waiting on you* counts every card in Work, including those `Ctrl+T M` hides, and the task PRs summed up under
Review, but not a card waiting on another repo. *Accepted* counts the task
PRs merged and the pitches accepted, whether from here or on GitHub. a-team counts from the day it's
installed: until it has a week's record the comparison is left out and *accepted* covers the days it
has, and with nothing recorded yet the title shows only what's waiting.

*Of yours* is the time you spent in Work in the last 7 days, and *per hour* what you accepted for
each hour of it. a-team times you only here, never on GitHub, and only while you're there: between
cards it stops counting 15 seconds after your last key, and on a card or in a report 2 minutes after
it, until the next one. Opening a card on GitHub with `g` on its card stops the clock until your next key in Work;
`g` in the reader doesn't. Time with a
card's reader open, commenting included, counts against that card, and a try counts in full, up to
30 minutes. Time in Work with no reader open counts as *other* for the team whose lane is selected.
Time in Overseer doesn't count. Neither figure shows until some time has been recorded.

To compare the teams day by day, open **Trends** in Commands (`Ctrl+E`). It charts the last 14 days,
one line per team, for what was waiting on you, what you accepted each day, the hours to accept:
the median time the tasks you accepted that day took from first entering Ready, or **Your time**,
in minutes a day. With *Your time* chosen, a table beside the legend splits this week's time by gate:
Triage, Pitches, Blocked, Review and Other. Under Other, three rows say what the time between cards
went on: **Finding a card** is moving between cards, columns and team tabs, *Go to team…* and
*What's new*; **Reports** is Trends, Spending and Decisions; **Settings & other** is Settings,
Commands and anything else. Other is their total, plus time recorded before the split, which
shows under Other alone.
`Left`/`Right` switch between them. Days before a team's record began are left blank,
and so are days with nothing accepted when charting hours. Underneath, a table lists each team's
waiting now and a week ago, what you accepted in the last 7 days, what its runs cost in that time,
and for the tasks you accepted, their median **Cycle** and how much of it was **With you**: In
review, or waiting for your answer to a question. Then
**First time**, the share of the tasks you accepted that had no comment from you on the task or its PR
once it reached review, like `75% of 12`, which leaves out docs PRs, dependency bumps and your own PRs,
so it can be out of fewer than *Accepted*; **Touches**, your comments per one of those tasks from review
onwards, where accepting isn't one; and **Untouched**, how many pitches finished in the last 7 days that you approved
without a comment while Pitched, and whose tasks and their PRs you never commented on. They show `–`
with nothing to count, and stay blank for a team with no record yet. Then **Yours (7d)**, your time on it in the last 7 days, and **/h**, what you accepted per
hour of it. Days before your time was first recorded are left blank in the chart, not zero, and these two
columns show `–` until some time is recorded. The **All**
row at the bottom covers every team. A task that entered Ready before its team's
record began isn't counted in either. `Esc` closes it.

To see what the money bought, open **Spending** in Commands (`Ctrl+E`). It rolls the cost of every
team's runs up by team, then by the vision theme each pitch serves, then by pitch, over the last 7
days, the last 30 or everything recorded. Each row shows its total, its runs and what each role
cost, with `–` for nothing. A pitch counts the runs on its tasks too, and a run on several items is
split evenly between them, so a team's 7-day total matches Trends. Under each team, *Discovery &
upkeep* is runs on no item, and *Other items* is runs on Ideas never pitched and on your own items.
The Lead gives each pitch its theme when it drafts it, and Spending follows it; a pitch with none is under
*No theme*. The foot says the costs are at API prices, and from which day. `Right` and `Left` expand and collapse a row, `Enter` on a pitch opens its card, and `Esc`
closes it. To change the period, `Tab` to the periods above the table and pick one with `Left`/`Right`.

On a narrow terminal, the tables in Trends, Spending and Decisions give way the same way: the column
that names the row (*Team*, *What* or *Decision*) shrinks first, cut with `…`, and then the columns
beside it drop, the last first. A figure is never cut. Spending keeps *Total $* longest, and Decisions
keeps *Scope* and the decision.

Each team has a tab, in the order the teams are set up, titled with the team and how many cards
wait in each column, after the column's icon: like `a-team 💡4 ◇ 2 PR1` for 4 in Triage, 2 in
Pitches and 1 in Review, with `⊘` counting Blocked. A `⛓` first counts the cards holding up a
task ([below](#holding-up-a-task)), like `tui ⛓ 1 ◇ 1 PR2`, so one on a tab you're not looking at
still shows. With `Ctrl+T M` on, it counts only your moves, and a
column with nothing showing isn't counted. Work opens on the first team with something waiting. Each tab has up to four
columns, left to right in the order work moves through them. A column with nothing in it is hidden,
and the one you're on is always the widest: two-thirds of the tab when two are showing, half when
more are. Only that column highlights its card, the one your keys act on; the others, and the other
tabs, keep their place for when you come back.

## Columns

| Column | What it holds |
|---|---|
| Triage | Ideas and pitches with no Priority, in the order the Lead recommends, highest first. Every open issue on the repo arrives here by itself. Nothing here is approved, and nothing the team found or someone else opened is pitched, until you give it one: the status bar says who opened it. |
| Pitches | Pitches waiting for your approval, at [the first place you decide](how-a-team-works.md#where-you-decide), and document pitches: a vision draft or review, or the Customer lead's docs proposal, which you agree to by accepting it. |
| Blocked | Anything of yours no other column takes: a card held at any status, or one whose turn names a role nothing will start a run for, which says what's stuck, like `dev answered on tui-style-guide#130, but nothing will start a run for it`. A card you've just handed to an agent with a comment stays out of Blocked for two dispatcher passes, so the dispatcher can wake a run for it first; where the team's dispatch is off, it shows here at once. Every task held for you, whoever held it: the Dev with a question, the Lead while breaking a pitch down, either of them asking for a secret (🔑), you, the dispatcher after runs that changed nothing, or nobody who said why. A Dependabot PR the Dev can't make build is here too, with the Dev's reason under it, and so is a green one GitHub keeps refusing to merge, with GitHub's. Pitches the Lead can't go on with until you answer are here too. So is a task waiting on a change in another repo, or a pitch in Building waiting on one or on a release, saying what it waits on, though it asks you nothing: it frees itself ([How a team works](how-a-team-works.md#the-board)). |
| Review | Finished work you can accept now: a task whose PR is ready to merge, the Customer lead's docs PR, or another team's Dev's PR to this repo once it's ready. |

Each column's heading counts its cards, and orders them with the ones [holding up a
task](#holding-up-a-task) first, then by Priority. Under the Review cards, a line sums up the work that's in
review but not ready for you yet, grouped by whose move it is, like
`1 with the Reviewer: #12 · 2 with the Dev: #14 CI failing · #15 still a draft`. A Dependabot PR the Dev is
making green only ever shows here, as `1 with the Dev: PR #653 (CI failing)`: [bumps merge by
themselves](how-a-team-works.md#dependency-updates).

## When main is red

When the latest CI on the default branch's head commit has failed, a line above the columns says so
within a dispatcher pass, like `⚠ main is red since b8f5bdd`. A run of the Lead starts for it and files
one fix task, naming the merges that broke it. The line then adds
`· fix #624 is with the Dev`, and the Dev takes that task before any other, or
`· fix #624 is waiting for you` once its PR is in Review, where its card says `fix`. Accept it as
usual. While the branch is red, a PR failing only the jobs the branch fails isn't the Dev's to fix:
the line under Review counts it as `2 waiting while main is red: #14 · #15`. Once the fix merges and
CI passes on the branch, the line goes away, and a PR still failing is the Dev's again, to bring up to date with the fix.

## A card

A card reads as the issue's number, then its title:

```
✓ ‹› #313  Help → Guide explains how a team works
  └ PR #320  Help → Guide explains how a team works
```

- **Whose move it is.** A green `✓` means it's yours. A dimmed `·` means an agent owes you an
  answer, and the card names the role in front of its title, like `#118  lead · ...`. It's theirs
  from the moment you comment on the issue or its PR until they reply. A `⋯` in its place means
  something you did to it is still being written to the board ([below](#while-its-being-written)).
- **What it is.** 💡 an Idea, `◇` a pitch, `‹›` a task, 📄 the Customer lead's docs PR, 🔑 a task
  [asking for a secret](#answering-from-a-card). Triage
  and Pitches show the kind in their heading instead, so only a card of another kind wears its own.
  After its number, the docs PR or proposal says `Customer lead`, a Dependabot PR `Dependabot`, and a
  [fix](#when-main-is-red) `fix`.
- **Its Priority.** The issue number is coloured by Priority, in the colours GitHub gives them:
  green for Low, amber for Medium, red for High and pink for Urgent. A task with none of its own
  wears its pitch's. An unranked card's number is plain.
- **The Lead's recommendation.** An Idea you haven't ranked shows the rank the Lead would give it
  after its number, like `#183  High? · ...`, and selecting it puts the Lead's one-line case on the
  status bar.
- **What a-team keeps of it.** Selecting a card puts the rest on the status bar after its number, like
  `#412 · Lead recommends Medium · theme: Consistently good UX`, with *shelved until <date>*,
  *skipped*, *held* or *waiting on <repo>#<n>* where they apply.
- **Who held it.** Selecting a held task in Blocked puts who held it and why on the status bar, like
  `#524 · held by the Lead · Reply here once…`, `#575 · held by you · wait until…`, or
  `#417 · held, no reason given`, or `#415 · held by the dispatcher · gave up after 3 runs: CI failed on PR #436 at 8cee3b4`. Once you've replied to the Lead, its card reads
  `#563 · lead · reading your answer` until the Lead has read it.
- **Its PR.** The pull request that closes a task hangs under its card as a row of its own.
- **Its branch.** Selecting a card with a PR (a task, the docs PR or a document pitch) ends the
  status bar line with the PR and its branch, like `PR #459 · feat/path-pickers`, and the reader
  heads its body with them and the base, like `PR #459 · feat/path-pickers → main`. `y` (**Cards →
  Copy branch name**) copies the branch, on the card or in the reader.
- **Its review.** With the [Reviewer](how-a-team-works.md#the-reviewer) on, a task whose PR it has
  reviewed says `reviewed` after its number, and how many points it left for you to consider, like
  `#412  reviewed · 1 to consider · ...`.
- **Trouble.** A task whose PR is failing CI, conflicts with its base, is still running CI or is still a
  draft is the Dev's to fix, so it isn't a card in Review: the line under Review names it and what's wrong,
  like `1 with the Dev: #124 CI failing`. With the Reviewer on, a green draft it hasn't reviewed yet is its
  turn instead: `1 with the Reviewer: #124`. A PR whose base just moved reads `resolving mergeable status` there until GitHub has worked out whether it
  still merges. Where the base requires branches to be up to date, a PR that falls behind it reads
  `behind main` until the dispatcher, within a pass, merges `main` into it, then `CI running` until CI passes on
  the result. Only one that conflicts wakes a Dev.

In kitty, WezTerm and Ghostty, which bundle a Nerd Font, the icons are that font's glyphs instead,
and a PR row wears a pull request glyph in place of `PR`. No terminal says which font it has, so if
the icons come out wrong, pick *Nerd Font* or *Unicode* under **Settings → Dashboard**.

The line at the foot says why the card you're on is where it is, like
`#118 · lead · answering your feedback since 08:14`, and how long ago the cards were synced.

In every area, at the top right beside the menus, an alert like `? #481 +2` says what has become your move since you
opened the app: a pitch in Pitched, a PR in review or the Dev's question, the newest and how many
others. `Ctrl+G N` (**Go → What's new**) or a click takes you to it, and each new card wears a `●`
before its title until you open it.

## Holding up a task

When a task waits on something, on its own team or another's, the card that would free it says
so after its number, wherever it is: Triage, Pitches, Blocked or Review.

```
✓ ‹› #81 ⛓ frees a-team #499  An app without AppShell can install the clipboard
     └ PR #84  An app without AppShell can install the clipboard
```

That's the card for the issue the task waits on, its pitch, or the PR that closes it, and it sits
at the top of its column. Selecting it puts the rest of the chain on the status bar, like
`a-team #499 waits on this · then MentalDesk.Tui's release · then a-team's bump`. The tag moves along
as each link is done, and drops off once the task is free.

The task's own card says which link it waits on now and whose move that is, like
`#499 ⛓ waits on tui-style-guide#84 · in review, yours`, then `#499 ⛓ waits on MentalDesk.Tui's
release · yours`. That card is in Blocked while the task is Ready, and stays in Review if its PR
is already up, so you can see that accepting it now would come before the change it needs. Once
that release is out, Dependabot's PR bringing it in merges by itself, and the task is free. Until it
does, the card says how the bump stands, like `#499 ⛓ waits on #653 · merges by itself`, or `· blocked, yours`
once [it has reached you](how-a-team-works.md#dependency-updates). A link in a repo no team here works in still shows on the task's card, but there's no tab to
tag.

The tag wears a link glyph where the icons are a Nerd Font's.

## Priority Inbox

When a card that's your move holds up other work, on any team, Work shows a **Priority Inbox** down
its right, titled with how many rows it has. Each row is one card: its team, the card, your move on
it and what it frees.

```
╭ Priority Inbox 3 ──────────────────────────────────╮
│tui      PR #130  review  frees a-team #672 · #673   │
│a-team   #828     review  frees a-team #831          │
│tuicode  #412     answer  frees tuicode #415         │
```

It holds only cards that a task, a wait on another repo or a Dependabot bump waits on, and only
yours: a card that's an agent's move frees nothing you can act on now. The card that frees the most,
directly or further down a chain, is at the top, so a review that frees two tasks is above one that
frees one. It's the same whichever team's tab is in front.

With nothing held up, the inbox isn't there and the columns take the whole width. It appears by
itself when something is, and goes again once it's freed. With the Assistant open too, they share the
right side as two tabs, *Inbox* and *Assistant*.

`Ctrl+G P` (*Go → Priority Inbox*) puts focus in it, and `F6` moves between it and the columns.
Selecting a row puts its whole chain on the status bar, like `⛓ tui PR #130 → a-team #672 → a-team #673`,
and `Enter` takes you to that card on its team's tab, where you act on it as usual. Drag its edge,
or with focus in it pick **Widen pane**, **Narrow pane** or **Reset pane width** in Commands (`Ctrl+E`),
to give it or the columns more room.

## Moving around

| Key | Does |
|---|---|
| Arrows | Move between cards and columns, stopping at the ends of a column |
| `Ctrl+PgDn` / `Ctrl+PgUp` | Go to the next team's tab, or the previous one's, round from the last to the first |
| `1` to `9` | Go to the first team's tab, the second's, and so on |
| `Enter` | Read the card, and on a card in Triage, rank it |
| `g` | Open the card, or the PR row you're on, on GitHub |
| `p` | Read the card and set its Priority |
| `Ctrl+T M` | Show only what's your move, or everything again. The foot says which, and it's kept for next time |
| `Ctrl+G N` | Go to the newest card that has become your move |
| `Ctrl+G P` | Go to the [Priority Inbox](#priority-inbox), while it's showing. `F6` moves between it and the columns |
| `r` | In a tab that couldn't be read, read that team again |
| `F5` | Read what's waiting again |

**Go → Team…** or **Go to team…** in Commands (`Ctrl+E`) picks a team by name: type
to narrow the list as in Commands.

The cards and their reasons come from a-team's record on this machine, so they show as soon as you
open Work. The record keeps them up to date with GitHub: every dispatcher pass syncs it, and so does
the app, once a minute while Work is in front. While the app's sync runs, Work's title ends in
`Syncing…`; once it lands, only the cards that changed redraw, and the selection stays where it
was. A new comment, review or CI result shows on its card after whichever sync comes first. A card
that has only just reached you has no reason in the record yet, so reading it syncs that team then
and there, and that team's cards take a moment longer. A sync short of GitHub API budget leaves the
cards as they were.

Work also reads the record when you press `F5`, and by itself every five minutes while it's in
front, its title ending in `Reading…` meanwhile. Coming back from Overseer puts you on the card you left, and reads again only if an agent has
started or finished a run, or five minutes have passed, since the last read.

Each team's tab is read on its own. While its first read takes more than a moment, it shows a
spinner and `Reading a-team's board…`. A team with nothing waiting says `Nothing waiting on you`,
and adds how many cards *Only mine* hides, as in `· 3 hidden by Only mine`, when that's why. A team
whose read fails says why in its tab, in red, with `r retry` under it, and the other tabs keep their
cards. A board GitHub sent back with items missing, twice, fails rather than showing some of its
cards, and says so: `Board read incomplete (100 of 358 items)`. A read again with cards on screen keeps them, with a spinner at the right of the tabs' top
border; if it fails, the cards stay and the foot says so in red. The foot's `synced 2m ago` says when the
cards of the team whose tab is in front were last synced from GitHub, `synced now` within a
minute of it. When a sync can't reach GitHub, the cards stay as they were and it says
`synced 14m ago · GitHub unreachable, retrying`, with the age of the last sync that worked.

## Reading a card

`Enter` opens the issue as it was written, then everything said since on it and on its PR, each
comment headed by who said it and when. The line under its title gives its Status, its Priority and
[what a-team keeps about it](how-a-team-works.md#what-a-card-says-about-an-item), like
`Idea · Priority none · Lead recommends Medium`. What you can do to it, like approving, commenting or
declining, is a button at its foot with its key; `g` (*GitHub*) opens it on GitHub, and `Esc`
closes it. `F1` lists every key that works where you are in it.

**Where it opens.** A card you've opened before on this machine opens at the first comment posted
since you last did, and each comment since then has `new` at the end of its heading. If nothing has
been said since, it opens at the newest comment. A card you've never opened, or one nobody has
commented on, opens at the top. A card in Blocked reads the same, and opens at the question: the
Dev's or the Lead's comment that holds the task, or the pitch's **Needs your answer** heading. In the body, `Alt+↑` and `Alt+↓` go to
the previous and next comment's heading, with the top of the body counting as the first.

Beside it, **History** lists what a-team has done to the card, newest first: each move, approval,
accept, decline, Not now, comment, Priority, recommendation, skip, review, link and dependency, with when
and who (`you`, the role: `lead`, `dev`, `customer` or `reviewer`, or `board` for what a-team did by itself). What
you or anyone else does on GitHub directly (a merge, a close, a comment)
appears there too, within a read or two of Work, with someone else shown by their GitHub login. A closed issue or
merged PR is Done.
Reopening one brings it back at its last move, with a line saying so: a task whose PR had
merged comes back Ready, to be built again. It
keeps history from the day it's installed. A comment you post from the reader appears there straight
away.
Each run the dispatcher started for the card is a line too: `running since 12:51` while it goes, then
how long it took and what it cost, like `run 38m · $4.12`. One that didn't finish says why:
`stopped` by you, `killed` at the time limit, `error`, or `died` with no result, and no cost.
Each of your visits to the card is a line as well: how long you spent on it and what you did, like
`6m · approved` or `1m · read`.
`Tab` moves between the body and History. `Enter` or a click on a comment's line in History shows
that comment in the body. `h` hides
History to give the body the full width, and shows it again; it stays as you left it until you
restart the app. On a terminal too narrow for both, the reader opens with History hidden.

**Read the Reviewer's review.** On a task the Reviewer has reviewed, the pane beside the body has two
tabs, **History** and **Review**. Review shows the Reviewer's comment on the task's PR as it wrote it,
**Needs changing** then **Worth considering**, each point with a box the Dev ticks once it has fixed it,
and its title counts the points not ticked yet, like `Review · 2`. `v` (**Show review**) brings it to the front with the cursor in it, from
anywhere in the reader, and shows the pane if `h` had hidden it; a click on a tab does the same. `Ctrl+PgDn`
(**Next tab**) and `Ctrl+PgUp` (**Previous tab**) switch between the tabs, showing the pane if it was hidden, and
with Review in front `h` brings History back instead of hiding the pane. `Tab`
moves between the body and the tab in front, and you select, copy and quote (`q`) in Review as in
History. Whichever tab you last had in front is the one the next reviewed task opens with, until you
restart the app. Any other card shows History alone.

**Make History or Comment wider or narrower.** Drag the border between it and the body with the
mouse, or, with the cursor in it, pick **Widen pane** or **Narrow pane** in Commands (`Ctrl+E`) to
change it by 5 columns, and **Reset pane width** to put it back. Neither has a key until you give one
under [Settings → Keyboard Shortcuts](teams.md#settings). Each keeps the width you chose
after a restart; a narrower terminal narrows them first, and a wider one gives their width back.
With History narrowed, the reader keeps it showing in a narrower terminal.

**Copy from it.** The body and History each have a cursor. Move it with the arrows, `Home`, `End`,
`PgUp` and `PgDn` (`Ctrl+Home` and `Ctrl+End` for the top and the end, `Option+←`/`→` or
`Ctrl+←`/`→` for a word), and hold `Shift` to select,
as in any editor. You can also drag with the mouse, or double-click a word, like an issue number or
a URL. `Ctrl+C` copies the selection, and `Esc` clears it. Over SSH it reaches your own computer,
with the terminal set up as [Copying and links](app.md#copying-and-links) says.

## Criteria

Reading a task in Review that has acceptance criteria, a **Criteria** list heads the body, above the
issue text, with a count like `4 of 7 left for you ticked · 6 checked by the team`. **Left for you**
comes first, then **Checked by the team**: the ones the Dev saw working on screen or proved with a
test, already ticked, with `screen` or `test` after them. The rest are yours to check.

When the card opens at the top, or you come back from a try, the cursor starts on the first box still
to tick. When it opens at a comment ([Reading a card](#reading-a-card) says when), `Ctrl+Home` goes to
the top of the body and the arrows reach the list. `Space` ticks or unticks the criterion it's on, the
team's ones too if you find one wrong. The box on the task's issue on GitHub changes to match, so
it reads the same everywhere, and History says `you ticked 9 of 13`. On a `screen` criterion, `Enter`
shows the Dev's picture for it full-window.

Ticking never stops you accepting: `a` only says how many are left, like `3 criteria not ticked`, and
`Ctrl+Enter` still accepts. A task with no **Acceptance criteria** section shows no list.

## Answering from a card

- **Approve a pitch.** Reading a pitch in Pitches, press `a`. It asks first ([Confirming](app.md#confirming)):
  `Ctrl+Enter` approves it and the card leaves, `Esc` keeps reading.
- **Reply.** Reading any card, press `c` to write a comment. It opens in a **Comment** pane on the
  left, with the body and History still beside it. `Tab` and `Shift+Tab` move between the panes,
  `Esc` in the comment goes back to the pane you came from, and `c` comes back to what you'd written.
  It moves and selects as in [a description](#adding-an-idea).
  `Ctrl+Enter` posts it from any pane: it's posted as you, joins the end of what you're reading, and
  the agent picks it up on its next run. With nothing written, it posts nothing: the pane's title
  turns red and the foot says `Comment is needed`. On a terminal too narrow for three panes, History
  hides while you write; `h` still shows it.
- **Quote what you're answering.** Select it in the body or History and press `q`. It goes into the
  comment where its cursor is, opening the comment if it isn't, as `> ` lines the agents read just
  as they read a quote reply on GitHub, and takes you to the comment below it to write your answer;
  `Esc` goes back for the next part. Closing the reader with something unposted in the comment asks
  before throwing it away: `Ctrl+Enter` discards it, and `Esc` keeps writing.
- **Answer a question.** Read it in Blocked, and reply with `c`. On a held task, reply that it's
  done and the agent that held it takes the hold off itself.
- **Give a secret the team asks for.** A task that needs a GitHub Actions secret only you can give waits in
  Blocked with a 🔑 and the secret's name, like `🔑 #702  lead · needs WINGET_TOKEN · …`, and the reader shows who
  asked, where it goes and why. On its card or in the reader, press `k` (**Cards → Give secret…**, or **Give secret…**
  in Commands), which the status bar offers as `k Give secret`. **Give a secret** says what's asked for, and says so if saving will replace one already set; type
  or paste it into **Value**, which shows `•` for each character, and press **Save**. It's stored with GitHub as an encrypted secret
  of the repo or the environment, under your own GitHub sign-in, so you need to be an admin of the repo. The task goes
  back in the Dev's queue, with no reply needed, and its history says `gave WINGET_TOKEN`. No agent sees the
  value, and it goes in no comment, record or log. If GitHub refuses, the dialog stays open with what you typed and says
  why; `Esc` gives nothing. If you'd rather not give it, or you set it in GitHub's settings yourself, reply with `c`,
  and the agent that asked reads your reply. **Value** takes one line, so set a value of several lines, like a GPG key,
  in GitHub's settings and reply.
- **Ask the Dev to fix what the Reviewer left to consider.** On a task that says `reviewed · N to
  consider`, reading it or with its card selected, press `f` (**Cards → Ask the Dev to fix…**).
  **Ask the Dev to fix #n** lists each **Worth considering** point with a check box, opening with why it's optional, and a `Note:`
  line for anything you want to add. `Space` ticks a point and `Tab` moves on. **Ask** (`Ctrl+Enter`)
  stays greyed out until a box is ticked. It posts one comment on the PR as you, quoting each ticked
  point and ending `Please fix these.` and your note, and the Dev fixes them all in one run. `Esc` asks
  for nothing. On a card with nothing to consider, or not yet reviewed, the command is greyed out.
- **Hold a task.** Work shows a Ready task only once it's held or waits on another repo, both in
  Blocked, so `h` (**Cards → Hold**) holds one that waits. **Hold #n** asks `Why:`; `Enter` or **Hold**
  posts your reason on the task, and the Dev leaves it alone. To hold any other Ready task, run
  `a-team board <team> hold you <n> <file>`, with your reason in `<file>`. `Enter` with no reason holds nothing: `Why:` turns red and the foot says `Why is needed`
  until you type one. `Esc` holds nothing.
- **Free what the dispatcher gave up on.** *Held by the dispatcher* means three runs started for exactly the same
  reasons each finished with nothing changed (`dispatch.maxRuns` sets how many), so it stopped starting them. It holds
  the task, pitch or PR, whatever its status, and its comment, which the reader opens at, gives the reason, the runs, what
  they cost and each one's last line. Reply with `c`, or press `h`, and a run starts for it on the next pass. A run that
  died or was killed doesn't count, and a new commit, a new comment or the item moving starts the count again.
- **Release a hold.** On a held card, the same `h` reads **Release hold**: it takes the hold off,
  whoever set it, and the card leaves Blocked for the Dev's queue. Reading a held task,
  `Ctrl+R` (**Release hold**, beside **Post**) does the same, posting anything you'd written first.
- **Decline it.** On an Idea or a pitch, reading it or with its card selected, press `x`. The
  Comment pane opens as **Decline #n: why?**, keeping anything you'd already written, and you can
  quote into it with `q` as into a comment. `Ctrl+Enter` posts your reason as a comment, closes the
  issue as not planned on GitHub, and the card leaves Work; History records it as `declined`, and it
  doesn't count as accepted. If the board refuses the decline, the status bar says why and the
  reason you typed is lost. A reason is required: with none, the pane's title turns red and the foot says
  `Why is needed`. `Esc` turns the pane back into a plain comment,
  keeping what you wrote, and declines nothing. To undo a decline, reopen the issue on GitHub: the card
  comes back at its last move.
- **Say Not now to a pitch.** On a pitch in Pitches, reading it or with its card selected, press
  `l`. The Comment pane opens as **Not now #n**, with **Back in [2] weeks** above it: `Shift+Tab`
  reaches the weeks, and `↑`/`↓` or typing sets any whole number from 1. A reason is optional.
  `Ctrl+Enter` posts it, with the date, as a comment, and the card leaves Pitches; the status bar
  says `#81 back on 25 Oct`, and History records `shelved until 25 Oct`. Until then the Lead won't
  pitch it again. After that it comes back at its Priority in turn, and the Lead says it was
  shelved and why. Changing its Priority brings it back sooner; clearing it leaves it in Triage.
  `Esc` turns the pane back into a plain comment and shelves nothing. Asking the Lead in a comment
  to shelve a pitch does the same, for the weeks you name or 2, and its reply gives the date.
- **Rank it.** `Enter` on a card in Triage, or `p` on any card, opens the reader with a row of
  ranks under it, **None** to **Urgent**, starting on the card's own, or on the Lead's
  recommendation if it has none, so `Enter` agrees with it. `←`/`→` or a rank's initial
  moves between them, and `Enter` sets it: the reader closes and the card moves to the column its
  new Priority puts it in. `Esc` closes without changing it. A task with no Priority of its own
  takes its pitch's, and says `Priority Medium, from its pitch` under its title; **None** on a task
  with its own clears it, and the status bar says it now follows its pitch. You can still scroll, comment with
  `c`, approve with `a` and open it with `g` while the ranks show; there, `h` picks **High**
  rather than hiding History.
- **Try it.** On a task with a PR, or reading one, press `t`. The terminal runs that PR's version,
  with its acceptance criteria printed first, **Left for you** and then **Checked by the team**; quit
  it to come back. If you were reading the task, it opens again on its [Criteria](#criteria) list,
  or where you left it if it has none, ready for `Space`, `a`, `c` or another `t`, and says there why
  the try failed if it did. While you're already trying that PR in another terminal, it says
  `#655 is already being tried (pid 48213): quit that one first` and leaves that try alone. A key
  pressed while your comment is still posting waits for it to post.
- **Edit a document pitch.** Reading a vision draft, a vision review or a docs proposal, which shows
  the file it proposes under its description, press `e`. The file opens in your editor (`$VISUAL`,
  else `$EDITOR`). Save and quit, and your change is committed to the pitch as you, and the reader
  opens again showing it. Quit without saving and nothing changes. If the pitch changed on GitHub
  while you were editing, nothing is overwritten: the reader says so, and where your edit is kept.
  A pitch that changes more than one file can't be edited here; `g` opens it on GitHub.
- **Accept finished work.** On a card in Review, or reading one, press `a`. It asks first:
  `Ctrl+Enter` accepts, `Esc` cancels, and `Enter` does nothing, so a stray one can't
  ([Confirming](app.md#confirming)), saying how many of a task's [criteria](#criteria) aren't ticked,
  if any. For a task, its PR is squash-merged and its
  branch deleted. The Customer lead's docs PR and another team's PR are merged the same way, and so is a document pitch,
  from Pitches: the card leaves, and the Lead's next run reads the new vision, or for a docs proposal
  the Customer lead's next run writes the docs it outlines. If it isn't ready yet,
  `a` says why instead.

### While it's being written

Approving, accepting, ranking or declining a card, and in Overseer pausing or interrupting
an agent or asking for a vision review, never makes you wait: carry straight on to the next card.
Each one is written to the board in the background, one at a time in the order you made them.
Approving, accepting, declining, shelving or ranking moves the card the moment you confirm it, in
Work and in Overseer, and the selection goes to the next card down. Anything else you do to a card
leaves it wearing `⋯` in place of its `✓` until the board has taken it. The status bar says what's
being written and how many more are queued, like `Merging PR #459… · 1 more queued`, and acting on
a card again says it's already under way. If the board refuses one, the card comes back where it
was, selected, the status bar says which card and why, and the rest still run.
Quitting while some are still queued asks first: `Ctrl+Enter` quits and drops them, `Esc` stays.
The one being written finishes either way.

## Adding an idea

Press `Ctrl+N`, or pick **New idea** from the Cards menu or Commands (`Ctrl+E`). **Team** starts on the
lane you're in, or the first team from Overseer. Type a **Title**, and a **Description** if
you like; `Tab` moves between the fields. **Priority** starts on **None**, which puts the idea in
that team's Triage to rank later; pick another with `←`/`→` and it goes straight into the Lead's
queue.

**Writing in a comment or description.** The reader's Comment and New idea's Description scroll to
keep what you're typing in view, with a scroll bar once the text is taller than the box.
`Option+←`/`→` (or `Ctrl+←`/`→`) moves a word, `Home` and `End` (`fn+←`/`→` on a Mac laptop) go to
the start and end of the row you can see, and `Ctrl+Home` and `Ctrl+End` to the start and end of
the text. Hold `Shift` with any of them to select; `Ctrl+A` selects everything.

**Attaching a screenshot.** On a Mac, a screenshot reaches a comment or a description in two keys:

- `⌃⇧⌘4` copies a screenshot to the clipboard; then `Ctrl+V` pastes it.
- `⇧⌘4` saves a screenshot to a file; then `Ctrl+U`, `Enter` attaches it.

An empty Comment or Description says `Write here. Ctrl+V pastes a screenshot.` until you type. There
are three ways to attach an image:

- **Paste it.** With a screenshot on the clipboard, press `Ctrl+V`. That works in every terminal,
  iTerm2 and Ghostty included. `⌘V` works too where the terminal passes on a paste with nothing in
  it; if it does nothing, use `Ctrl+V`. With text on the clipboard, both paste the text. With
  neither, the dialog says `Nothing to paste.` and how to get a screenshot.
- **Drop it.** Drag a `.png`, `.jpg`, `.gif` or `.webp` file onto the terminal. A dropped file of any
  other kind pastes its path, as before.
- **Pick it.** `Ctrl+U` opens **Attach image file**, a file browser: `../` and folders first, then
  files by name. `Enter` on a folder goes into it, and `Backspace` with nothing typed goes up. Typing
  searches this folder and every folder below it, and a path starting with `~` or `/` goes straight
  to that file. `Enter` on an image attaches it, and `Esc` closes the browser. On a Mac, if you took
  a screenshot in the last 10 minutes, and since you last picked a file, it opens in the folder you
  save screenshots to (the Desktop unless you've changed it) with the newest one selected, so `Enter`
  attaches it. Otherwise it opens in the folder of the last file you picked, or the first time in
  your screenshots folder, else the Desktop, else your home folder.

A line like `![Screenshot 2026-10-13 at 07.02.09](uploading…)` goes in at the cursor, and becomes the
image's link once it's up; edit, move or delete it like any other text. The bar says
`Attached <file>  •  412 KB`, or `Attach failed:` and why, leaving what you wrote as it was. Images
go up to 10 MB. `Ctrl+Enter` won't post or add until every image is up.

The image is stored on the `a-team/attachments` branch of the team's repo, which a-team starts the
first time you attach one and never merges, and shows inline on GitHub. The agents look at it when
they read what you wrote, and a reply about it says what they saw. **In a public repo, attached
images are public.**

**Seeing a screenshot.** In a terminal that draws pictures (iTerm2, Ghostty, WezTerm, kitty or
Windows Terminal), the reader draws each image in the body and its comments as wide as the pane.
That includes the pictures the Dev puts in a task's PR under **What it looks like**: one per screen
the task changes, under the line saying what it shows, and replaced when a fix changes the screen.
So do the pictures the Lead puts in a pitch under **What it'll look like**, where the team has
[Mockups](how-a-team-works.md#pictures-in-a-pitch) on.
Put the cursor on one and press `Enter` to see it full-window; `Esc` closes it. In the Comment pane `Enter` starts a new line, so put the cursor on the image's line and pick
**View image** from Commands (`Ctrl+E`). In any other terminal, over a connection that doesn't pass
pictures on, or for an image your `gh` login can't read, the line stays as text and `Enter` opens
the image on GitHub. PNG, JPEG and GIF images are drawn; a WebP stays as its line. While you're
writing, the Comment pane and New idea's Description show the line, not the picture.

Over SSH the dashboard can't read your own machine's clipboard: pasting pastes text as before, and
the bar says to drop the file instead.

`Ctrl+Enter` adds it: the issue is opened as you, put on the team's board as an Idea and ranked if
you chose a Priority. Work reads again straight away, and the bar says `#<n> added to <team>'s
ideas`. With no title it adds nothing: `Title` turns red and the foot says `Title is needed`. If a step fails, the dialog stays open with what you wrote and says which step; `Ctrl+Enter`
tries again from there. `Esc` cancels, asking first if you've typed anything: `Ctrl+Enter` discards
it, and `Esc` keeps writing.

**From what you're reading.** Press `Ctrl+N` in a card's reader, or pick **New idea** from Commands
(`Ctrl+E`) there. **Team** starts on the card's team, and the **Description** on a link back to the
card. Select lines in the body first and they're quoted above the link, which goes to the comment
they came from (the first, if they span two). The new issue shows on the card's GitHub timeline as
"mentioned this", and closing the dialog leaves you in the reader where you were. While the ranks
show, `Ctrl+N` files none; Commands still files an idea from there.
