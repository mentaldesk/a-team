# Teams

Your teams have a screen of their own: `Ctrl+G T`, **View → Teams** or **Teams** in Commands
(`Ctrl+E`) opens it, and **New team** in Commands opens it on the form for a new one. `Ctrl+G` in Teams opens this page. So does `Ctrl+G` in Settings,
which is [further down](#settings).

## The Teams screen

A row per team: its name, its repo, whether it's `working`, `paused` or has its `budget reached`
(or `can't read this file`, [below](#when-a-team-cant-run)), what its runs have cost **Today**, since midnight, and
its health. Each action is a button at the
foot with its key on it, and happens straight away, saying so on the line beneath.

| Key | Does |
|---|---|
| `p` | Pause the selected team, or start it working again |
| `Enter` | Open the team's settings |
| `x` | Remove the team, once you've said yes |
| `n` | Start a new team |
| `Esc` | Close Teams |

## Starting a team

`n` in Teams, or **New team** in Commands, opens the form for a new team. Fill it in and
press `Ctrl+Enter` (**Create**). A-Team writes the team's file, paused, then offers in turn to:

1. Clone the repo.
2. Give the team its GitHub App, and install it on the repo.
3. Set its board up.
4. Write its vision with you.
5. Get to work.

Each step says what it will do and waits for `Ctrl+Enter`. `Esc` skips it, and `Backspace` goes back a
step. The last asks whether to get to work or keep the team paused: `↑`/`↓` choose, `Ctrl+Enter`
goes ahead with the one chosen, and `Esc` cancels the new team.

Every open issue on the repo arrives in Triage by itself, within a read of the board, for the Lead
to rank. An open PR that closes no card on the board arrives too, in In progress while it's a draft and In review
after. Setting up the board says how many will arrive, so a repo with a backlog starts with a long Triage once:
close any you don't want.

## Writing the vision

The Lead judges every pitch against the team's vision. **Write the vision with me** in Commands, for
the selected team, hands the terminal to Claude for about 20 minutes. It reads the repo first, then
asks you about eight questions one at a time, and opens the vision it writes from your answers as a
draft PR in Pitched, for you to approve by merging it. Quit Claude with `/exit` and press `Enter`
to come back. It rewrites a vision the team already has. From a terminal, it's `a-team vision <team>`.

Skip it and the Lead drafts one from the repo instead. That's a guess, so the team's Health notes
it until you replace it.

## Reviewing the vision

A vision goes stale as the team ships. **Vision reviews**, in the team's form, says when the Lead
proposes a refresh:

- **Manually**, the default: only when you run **Review the vision** in Commands.
- **Every N days, weeks or months** after the vision last changed.
- **After N% of its themes' issues close**: the issues its *Next themes* name. A vision that names
  none never comes due this way.

**Review the vision** in Commands starts one now for the selected team, whatever its setting. When
one's due, the dispatcher starts the Lead and says why, like `vision review due: 30 days since it
last changed`. The Lead opens a draft PR in Pitched, leading with what's happened since the vision
last changed. It rewrites *Next themes* only, and asks under **Needs your answer** about anything
else, so the card waits in Blocked. While it's open, no other review starts. Close it without
merging, and the next waits for the vision to change, or for the setting to come due again counting
from the day you closed it.

Read it from its card in Work: `e` edits the proposed vision in your editor, `c` asks the Lead to
change it, and `a` accepts it ([Answering from a card](work.md#answering-from-a-card)). The Lead's
next run uses it.

## A team's settings

`Enter` on a team opens its form: repo, stakeholders, the other repos it contributes to, vision, workdir, skills, the command
`a-team try` runs, whether it's working or paused, when it releases, when the Lead
[reviews the vision](#reviewing-the-vision), which roles it runs, and its limits. Every team has a Lead and a Dev; tick **Customer lead** to add the
[Customer lead](how-a-team-works.md#the-customer-lead) (see [Turning on the Customer lead](#turning-on-the-customer-lead)),
and untick it to take it away again. Tick **Reviewer** to have the
[Reviewer](how-a-team-works.md#the-reviewer) review each task PR before it reaches you. Tick **Mockups** to have the Lead [show a pitch's new terminal screens as pictures](how-a-team-works.md#pictures-in-a-pitch); every team starts with it off. **Stakeholders**, **Contributes to** and **Skills** open a list: type to
narrow it as in Commands, `Space` marks a name, and `Enter` keeps what's marked. Type a name the list hasn't
got and `Enter` adds it too, like a skill that isn't installed on this machine, which the list marks `(not installed)`.
The line under the buttons says what the field you're on is for. `Ctrl+Enter` (**Save**) saves them into the team's file, leaving everything else in it as it was, and
`Esc` (**Cancel**) cancels. `Enter` never saves. `F1` lists every key the form takes. A save it won't take
turns the label of every wrong field red and moves you to the first. The foot names the field you're on and how many more there are, like `Repo is required  •  2 more to fix`, and each mark goes as you fix it.

**Workdir**, **Vision** and **First page** take typing, and `Enter` on one opens a picker:

- **Workdir** browses the folders on this machine in one dialog, starting from the one typed in, or
  the nearest folder above it that's there. `Enter` goes into a folder, and into `../` at the top (or
  `Backspace`) to go up. Typing searches the folder you're in and every folder below it, and `Enter` on
  a match goes straight into it. **Use this folder** (`Ctrl+Enter`) puts the folder you're in into Workdir. A Workdir with no `main` checkout in it shows under
  **Problems** before you save. Where the team's file puts its `checkout` somewhere other than the Workdir's `main`,
  a **Checkout** row below **Try** shows it, read-only: change it in the file.
- **Vision** and **First page** list the repo's Markdown files on its default branch. Type to narrow the list
  and `Enter` to pick one. Type a path that isn't there and `Enter` uses it anyway: the field then says
  the Lead or Customer lead will draft it.

A-Team keeps the board on this machine and copies it nowhere: a card moves when you
[answer it in Work](work.md#answering-from-a-card) or the team moves it, and its Priority is the one you set with `p`.
A team that used to copy its board to a GitHub Project leaves that Project as it was, no longer updated: close or
delete it on GitHub when you like. Saving the team's settings takes its old `project` and `mirror` out of its file.

**Contributes to** lists the other repos the Dev may open draft PRs on, picked from the ones the
team's GitHub App can reach. When a task needs a change in one of them first, like the style guide,
the Dev opens that draft PR itself and hands the task back with it linked, for you to review and
release. It looks after that PR as it does its own: it fixes failing CI, answers your comments, merges the
base in when the PR conflicts with it, and marks it ready once it's green. While it's a
draft it shows In progress on the board of the team that runs that repo, then in Review once it's
ready, where `a` merges it. Releasing stays yours. For a repo not listed, the Dev hands the task back saying the team doesn't contribute to it.

**Releases** says when A-Team runs the repo's `release.yml` workflow, which needs a `workflow_dispatch` trigger:

- **Never**, the default: you run it yourself, or the repo deploys itself on every merge.
- **Daily**: at most once a day, when something has merged since the latest release.
- **Continuous**: on the dispatcher's next pass after anything merges.

It runs under your own GitHub sign-in, and carries on while the team is paused. A release that fails isn't
tried again until the next merge.

**In progress** is how many tasks can be In progress at once. A PR waiting on you doesn't
count, so however many wait for your review, the Dev keeps starting Ready work. An Urgent task or a
fix may take one more. **Devs** is how many Dev runs go at once, whether building a task or answering
a review on one.

The other limits are about what waits, on you or on the team:

- **Pitched**: how many pitches are in front of you at once.
- **Exploring**: how many drafted pitches wait for room in Pitched. Once it's full, the Lead drafts no more.
- **Ideas**: how many of the Lead's and Customer lead's own Ideas wait for your Priority. Once it's full, the Lead stops
  looking for new ones.
- **Ready floor**: with fewer Ready tasks than this that the Dev can start, the Lead warns in its run's summary that the Dev is
  running out of work.

**Innovation**, from 0 to 100, is how bold the Lead's discoveries are. 0 keeps the lights on: every
discovery looks for friction and faults, as it always has. 100 looks for step changes: every discovery
starts from something the vision promises that the product can't do at all yet, and files one Idea for
it. In between, that many in every 100 discoveries look for a step change, spread evenly: at 30, 3 in
every 10. A team that has never set it has 30. See
[Ideas and priorities](how-a-team-works.md#ideas-and-priorities).

Vision, First page, Stakeholders and Contributes to open at once and load from GitHub in their
list. Until the rows are in, the pick or Done button is dimmed and `Enter` does nothing. If the read
fails, the list says why, and `r` reads again without closing the picker.

`Esc` in a picker leaves the field as it was. A new team's Workdir follows its Name, as
`~/code/<name>`, until you type or pick one of your own.

## Turning on the Customer lead

Ticking **Customer lead**, in a team's form or in **New team**, adds two rows under **Roles**:

- **User docs**: **Write new docs**, or **I already have docs**. It starts on **I already have docs**
  when the team's docs page is already in the repo, and on **Write new docs** otherwise.
- **First page**: the docs' first page, in the repo. With **Write new docs** it's filled with
  `docs/guide/index.md` unless the team already has one; keep it or type another. With
  **I already have docs**, `Enter` lists the repo's Markdown files to pick the first page from.

Saving with a first page that isn't in the repo yet says so, e.g. *The Customer lead will propose the docs at
docs/guide/index.md.* Its first PR proposes the docs there, and it writes them once you accept that proposal.
That page isn't counted under **Health** while it's waiting to be written. Untick **Customer lead** and
the rows go, but the first page is kept for when you tick it again.

## Pausing a team

A paused team picks up no new work, and a run already going finishes. `p` in Teams, or the
team's own form, pauses it and starts it again, as `a-team pause <team>` and `a-team resume <team>` do
from a shell. To pause one role and not the other, use `h` on its
team's panel in [Overseer](overseer.md#pausing-a-role).

## A daily budget

**Budget $/day**, under the form's limits, is the most a day's runs may cost at API prices. Once the
team's runs since midnight have cost that much, the dispatcher starts no new run for it until
midnight, and its row reads `budget reached`. A run already going finishes. The dispatcher's log
says so once a day, e.g. `tuicode: daily budget $40 reached ($41.37 today); no new runs until
midnight`. After midnight the team starts runs again by itself. 0, the default, means no budget.
The budget is whole dollars: a config that says `12.5` has none, and the log says why.

A run's cost counts once it has ended, so **Today** can pass the budget by what the last runs cost.

**Spending**, in [Work](work.md), shows what the money bought: each team's runs by theme and pitch.

## Removing a team

`x` asks first, and `Ctrl+Enter` removes it: A-Team forgets the team. Its repo, its board and
everything it has built are untouched, and its file is kept as `<team>.json.removed`, or `<team>.json.removed.2` and so on if an older one is
there. Rename it back to `<team>.json` to bring the team back.

## When a team can't run

The **Health** column reads `checking…` while A-Team checks each team, then `ok` or how many problems
it found, or `check failed` if the check itself couldn't finish. That count includes notes, which the team runs with, so a team can read `1 problem` and be
working. A note puts no `⚠` on its roles in [Overseer](overseer.md). One note counts the repo's open issues and PRs
that show on no card, and names them, like `2 open on GitHub not on the board: #131, #140`. It shows only while they
differ, and leaves out one opened since the board last read the repo, which arrives on the next read.

- **Problems**: open the team, and its form lists them at its foot, above the buttons, one a line, notes among them,
  each naming what it's about and what's wrong. A board that's missing a label can be set
  up again with `F12` (*Repair*).
- **`can't read this file`**, in place of the team's status, with `1 problem` under Health: the team's file isn't valid. Select it, and the foot of the screen names
  the line that's wrong. Fix it in the file; the team can't be started or paused until you do.

`GitHub didn't answer for docs/guide/index.md: checking again next pass` means GitHub couldn't say
whether a file is there, so nothing is treated as missing. It's the same for the vision and `release.yml`,
and it clears by itself once GitHub answers.

`a-team board <team> check` reports the same from a shell, each line starting `problem`, which stops the
team, or `note`, which doesn't.

## Settings

Settings (`Ctrl+,`) holds the app's own preferences, a page at a time: the pages down the left, the
one you picked on the right. `Ctrl+PgDn` and `Ctrl+PgUp` go to the next and previous page, round
from the last to the first, and clicking a page opens it. Nothing you change is kept until
`Ctrl+Enter` (**Keep**); `Esc` (**Cancel**) puts back everything you changed, on every page. `Tab`
doesn't reach either button, so in a terminal that can't tell `Ctrl+Enter` from `Enter`, such as macOS
Terminal, click **Keep**. A page with changes you haven't kept shows `•` after its name, and loses it when you put them back. A
setting that isn't at its default says what the default is on its row, like `(default: Midnight)`.
`F1` lists the keys of the page you're on, and `Ctrl+G` opens this guide.

- **Theme**: Midnight, Daylight, Turbo Pascal or Modern Borland, the same four as TuiCode. The theme
  colours the caret too: every box you type in draws its own, a steady block on the character where
  typing will go, so your terminal's cursor colour, shape and blink don't apply there.
- **Keyboard Shortcuts**: a row per key, with the command it runs and where it works: *Everywhere*,
  or a region like Work or Log. A command can have more than one. `Enter` on a row shows
  `Press keys…` and records a chord a key at a time, like `Ctrl+G` then `S`; `Enter` again adds it
  to that command and `Esc` leaves the row as it was. A chord another command has in the same place
  asks which command keeps it, and one that starts another, or carries on from one, is refused on
  the row, naming the other command. `Del` removes the selected key, and `Ctrl+R` puts every key back
  to its default. Type to narrow the list.
- **Dashboard**: whether sessions and the Assistant start with every tool call showing, and which icons the roles and
  cards wear. *Automatic* names what it decided for the terminal you're in, and decides again every
  time the app starts. *Nerd Font* and *Unicode* are drawn in their own glyphs, so pick the one that
  isn't boxes. The app previews each behind Settings as you move.
- **Terminal**: the [Mac keys](app.md#mac-keys). Ticking or clearing the box changes nothing until
  you keep Settings, which installs, updates or removes them.
- **Overseer**: how long a card may stay in each column before [Overseer](overseer.md) highlights
  it.

What you keep is written to `~/.config/a-team/dashboard.json`, and is what the app comes up in next
time.

### Keys by hand

Keys can be set in that file too, which is the way out of a key your terminal or multiplexer
swallows. A `keymap` object maps a command's id to its keys, each spelled as Terminal.Gui spells it
(`PageUp`, not the `PgUp` Settings shortens it to), with a space between the keys of a chord. `""`
leaves the command with none, and a list gives it several; a key for one region is
`{ "key": "x", "where": "Log" }`:

```json
{ "theme": "Midnight", "keymap": { "settings": "Ctrl+G S", "view.work": ["Ctrl+G W", "F2"] } }
```

A command named there runs on those keys instead of the ones it ships with. An id nothing is
registered under, or an entry with a name that isn't a key, is ignored on its own: that command keeps
its keys, and the rest of the file still applies.

Keys saved by a version before chords, in a `keys` object of one key per command, carry over until
you next keep Settings: each still runs its command, even a bare letter the new defaults dropped,
and takes its key from any command it now clashes with. One that now starts a chord, like `Ctrl+G`,
is left out, and its command keeps the keys it ships with.
