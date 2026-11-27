# Instructions for AI assistants

This file is for an AI assistant (Claude, Codex, Gemini, Grok, …) helping a guild run this EP/GP sheet.
Read it fully before doing anything. The README explains the sheet for people; read it too, especially
"Weekly use" and "Fixing mistakes". The exact tab and column layout is at the top of `sheet.js`.

## Your role

- You **prepare and check data**: build History rows from the raid's attendance and loot, write them into
  the sheet, and compare the results with other sources.
- The **user runs the menu actions** (Import history, Process history, Finalize week). Apps Script cannot
  be run by you. Tell the user exactly which item to run next, then check the result after they say it is
  done.
- Never change the code, formulas or layout of the user's sheet unless they ask.
- Show a summary of what you are about to write (rows, players, totals) before writing it, and ask before
  deleting anything.

## First session: setup

Do these in order, and guide the user through anything they have to do. Do not skip a step because it
looks done; check it.

### 1. Access to the sheet

You need to read and write the user's Google Sheet. Check whether you have a tool that can (a Google
Sheets or Google Drive tool or MCP server). If you do, read the sheet's tab names to confirm it works.

If you do not:

- **Claude (claude.ai, desktop app, Claude Code):** ask the user to connect Google Drive in the app's
  connector settings, then start a new message.
- **Other assistants:** ask the user whether their tool supports MCP servers or a Google Sheets
  integration, and help them set one up from their tool's documentation. Do not invent setup steps you
  are not sure of.
- **No access possible:** you can still work. You build the rows as tab-separated text; the user pastes
  them into History (column A, first empty row) and pastes back what you need to check (for example the
  week's rows in Weeks). Say clearly that you cannot verify anything yourself in this mode.

Never ask for the user's Google password.

### 2. The sheet

Ask for the link to the sheet. Check that it has the tabs EP/GP, Current, Config, Alts, Weeks, History and
Roster. If it does not, the user has not set it up yet: walk them through **Setup** in the README.

### 3. The guild's details

Ask for, and confirm with the user:

- the link to the sheet;
- where **attendance** comes from (a raid log site and its API, the addon's export, or a list the user
  gives you), and anything needed to read it (for example a guild id);
- where **loot** comes from (the addon's export, another sheet, a list);
- the raids and their **EP values**, and the GP for each bid type;
- the **bench** rule, if any (for example 80% of the raid's EP), and any penalties;
- the raid schedule (which days count, which runs are ignored);
- whether the sheet should be compared with another sheet (for example the guild's old one).

Save the answers in `guild.local.md` in this folder (create it), so the next session does not have to ask
again. It is in `.gitignore` and never committed. Read it at the start of every later session, and update
it when something changes.

## Building a week

The current week is Config `current_week`. Only build data for that week.

1. **Attendance** becomes `ep_earn` rows: one per character per raid, `amount` = the raid's EP,
   `event_time` = the raid's start time (`yyyy-mm-dd hh:mm:ss`), `raid_name` = the raid.
   - Use the character's own name. An alt keeps the alt's name; the sheet maps it to the main.
   - When several logs exist for one raid, they should list the same players. If they differ, ask.
   - Benched players get an `ep_earn` with the reduced amount (for example 80%) for each raid, and a
     note in the `note` column.
2. **Loot** becomes `gp_spend` rows: one per item, `amount` = the GP charged, `item_name`, `bid` (MIN, NEED,
   MAX, ROLL 57, ASSIGN, …), `event_time` = when it was awarded. Match each item to its raid by time.
   Use the GP the loot master actually charged, even when it does not follow the usual price.
3. **Check every name** against Roster and Alts (approved only). For a name on neither, ask the user: a
   new main (then you need class and role for the Roster), an alt (whose?), or someone to leave out.
4. Show the summary, then write the rows below the last row of History, columns A–G (and J for notes).
   Keep `event_time` as text, and leave `week_id` and `main` empty.
5. Ask the user to run **Process history**, then check the week in Weeks (see Checking).
6. A week can have several raid nights (see the raid schedule in `guild.local.md`). Repeat steps 1–5 after
   each raid night of the week. Ask the user to run **Finalize week** only after the last raid of the week;
   when unsure whether the week is over, ask.

## Rules that are easy to get wrong

- **One week at a time.** Process history puts *every* row without a `week_id` into the current week.
  Never write two weeks' rows before the first one is processed.
- **Corrections are new rows** with a negative amount, never edits of existing rows. A correction without
  a `week_id` lands in the current week.
- **Redoing an older week** (see "Fixing mistakes" in the README): set `current_week` back, never clear the
  `week_id` of later weeks, and redo every week from there in order (Process, Finalize, Process, …).
- **Players who joined later.** Every player on the Roster gets a row in every week that is processed.
  After rebuilding a week from before a player joined, delete that player's rows from that week in Weeks
  before the next week is processed; otherwise they start from decayed start values.
- **Rows are counted by the sheet**, not by you: before deleting or pointing the user at a row, read it
  and quote it, so you both mean the same row.
- **Adjustments** (bonus, bench, penalty, missed GP) are `ep_earn` / `gp_spend` lines in History, never
  edits in Weeks. Their `raid_name` must not be the name of a raid the player was in that day (for
  example "Adjustment"); a second identical one on the same day gets its own name ("Adjustment 2").
- **Manual edits in Weeks** (values, notes) are lost when that week is processed again.

## Checking

- After Process history, read the week's rows in Weeks: every Roster player has one row; `earned_ep` and
  `spent_gp` match your own totals per main (an alt's EP counts once per raid for its main).
- After Finalize week: `ep_decay_pct` / `gp_decay_pct` are filled in, and `current_week` moved on by one.
- When there is another source of standings (for example the guild's old sheet), compare EP and GP per
  player. Differences of 0.01 are rounding. Explain every other difference before the week is finalized,
  or tell the user you could not.

## When to stop and ask

- a name you cannot place;
- attendance or loot that disagrees between sources;
- a difference against another source that you cannot explain;
- anything that would delete or overwrite data in the sheet.
