# Style guide

Applies to everything in this repository: documentation for any game or tool, learn/ references, scripts, tests and commit messages. It is written for people and for AI agents; [AGENTS.md](AGENTS.md) points agents here.

Draft, 6 November 2026. The model page for documentation is [40-backup-restore.md](docs/wow/40-backup-restore.md). Where an old page breaks a rule, the old page is the one to fix.

## 1. Who we write for

Someone at a terminal doing one task. They read to act, not to learn how the tool is built. Assume they can use Linux; do not assume they know the specific game, database or tool. Define a term once, in the first guide that needs it, then link to it.

**Exception: beginner pages.** [docs/introduction.md](docs/introduction.md) and [docs/start-here.md](docs/start-here.md) are for readers who do not know Linux, servers or the Windows tools. Write them in plain words that a child can follow, with one comparison per idea and a note where the comparison stops being true. Keep them short, because the reader is often tired. Every other rule in this guide still applies. Technical guides link to the beginner pages instead of repeating them.

## 2. Shape of a guide

1. Title, then one or two sentences: what this does and when to use it.
2. **Short version:** the commands, in order, with no explanation.
3. **Before you start:** only real prerequisites.
4. **Steps:** one action per step. Command first, then at most one or two lines on what it does or what you should see.
5. **Check it worked:** the expected output or behaviour.
6. **If it fails:** a table of symptom and fix.
7. **Not covered**, and **what has been tested** (section 7), when relevant.
8. References.

Reference pages (aliases, config options, commands, IDs) are tables, not prose.

**Short version rules.** A short version is a summary for readers who already know the steps; the numbered steps below it are for everyone else, and the page says so. If it contains a command block, say directly above the block: run the commands one at a time and wait for each to finish; do not paste the whole block. Put instructions that are not commands in parentheses or in a numbered list, not inside the code block.

## 3. Writing rules

These are rules, not suggestions. **If a situation is not covered here, do not invent a convention.** Copy the nearest example in [40-backup-restore.md](docs/wow/40-backup-restore.md), or ask the maintainer. Do not drift into a different voice, structure or level of detail as a session gets long: re-read this section before starting each page.

### 3.1. Voice

- **Imperative, second person.** "Run `wow-start`." "Check that both sessions exist." Not "The user should run" or "We will now run".
- **Present tense.** "The script stops." Not "The script will stop" or "would stop".
- **Short sentences.** Aim for under 20 words. Split any sentence with more than one "which", "that" or "because".
- **No first person.** No "I", "we", "let's".
- **No filler, no praise, no marketing words.** Forbidden: "simply", "just", "easily", "powerful", "robust", "seamless", "comprehensive", "it is worth noting", "it should be noted", "please note", "as mentioned", "in order to" (write "to"), "utilize" (write "use"), "terminate" (write "stop"), "require" (write "need"), "validate" (write "check"), "ensure" (write "make sure" or just state it).
- **No emoji, no decorative symbols, no exclamation marks.**
- **No hedging.** Forbidden: "might", "should work", "generally", "typically", "in most cases", "probably". Either state what happens, or state the exact condition ("on Debian 13 with MySQL 8.4") or mark it **Unverified**.

### 3.2. What goes in a step

- **Command first.** The step title, then the command in a code block, then at most two lines: what it does or what you should see.
- **One action per step.** Two actions are two steps.
- **Show expected output** when the reader cannot otherwise tell it worked. Trim it to the lines that matter.
- **State where to run it** when it matters: which user, which directory, inside or outside tmux, in the shell or in the worldserver console.
- **State what to do on failure** by linking to the guide's "If it fails" table, not by explaining inline.

### 3.3. Paragraphs and lists

- **At most four sentences per paragraph. At most one idea.**
- **Three or more parallel items become a list.** Two items can stay in a sentence.
- **Lookups become tables** (alias to action, symptom to fix, option to meaning). Do not write a table with one column.
- **No nested lists deeper than two levels.**
- **No paragraph over 100 words.** If you wrote one, it is a status note, a history note or script internals. Delete it, shorten it to one line, or move it to the right place (section 5).

### 3.4. What does NOT belong in a guide

- How the script works inside (pane IDs, option parsing, check order). It goes in the script's header comment.
- Why the maintainer chose something, or what happened while testing. It goes in `ROADMAP.md`.
- Test history, dates of fixes, "now", "recently", "newly", "has been updated". A guide describes how things work today.
- Anything already said on another page. Link to it.
- Opinions and advice the reader did not ask for. A recommendation is allowed only if it prevents data loss or a broken server, and then it is one line.

### 3.5. Warnings

- A warning is for data loss, a broken server, or something that cannot be undone. Nothing else gets one.
- **One warning, once, at the step where the risk is.** Format: a single line starting with `**Warning:**`, saying what is lost and what to do instead.
- Never use "Important", "Note" or "Caution" boxes. If it is not a warning, it is a normal sentence or a table row.

### 3.6. Consistent words

Use one name for one thing, everywhere. Do not vary for style.

| Use | Not |
|---|---|
| server (both programs together) | game server, realm host |
| `authserver`, `worldserver` | auth server, world server, auth, world |
| tmux session | screen, terminal session |
| backup, archive (a backup folder) | snapshot, dump set |
| Standard backup, Full backup | basic, complete, partial |
| stop the server | kill, shut down (unless it is the `server shutdown` console command) |
| orderly stop (`server shutdown`, then `Ctrl+C` in authserver), quick stop (`wow-stop`) | conservative/graceful stop, normal stop |
| the maintainer | the author, the owner |
| Debian host | the box, the machine, the VM (unless it is one) |

When a new term is needed, define it once on first use in the guide that needs it, then add it to this table.

### 3.7. Before you finish a page

Check every item. If one fails, fix it before committing.

1. Every step has a command (or an action) first, an explanation after.
2. No paragraph over four sentences; none over 100 words.
3. None of the forbidden words in 3.1 appear.
4. No script internals, history or test stories (3.4).
5. Each warning is a single `**Warning:**` line at its step (3.5).
6. Terms match 3.6.
7. Each command was checked against the current script or upstream docs.
8. Every command and warning from the old version is present, or its removal is justified in the commit message (section 9).
9. The page has "If it fails" and, where relevant, "Not covered".

### 3.8. Beginner pages: tone

These rules apply to [introduction.md](docs/introduction.md) and [start-here.md](docs/start-here.md). They are strict because beginners are afraid, and because an AI tends to drift into cheerful reassurance.

- **Respect means being exact.** Do not praise, cheer or comfort. Forbidden: "easy", "simple", "straightforward", "quick", "trivial", "no big deal", "don't worry", "relax", "nothing to be afraid of", "you can do it", "great job". Nothing about Linux is easy for a first-time reader.
- **Never rate a step.** Do not call a step easy or hard.
- **Do not tell the reader what they feel.** State what is normal: "Nothing appears while you type a password. This is normal."
- **Say it before the step.** Where a step looks like a failure but is normal (hidden password, a long wait, coloured text), say so in one sentence before the step.
- **Do not promise outcomes.** State what the reader will see.
- **Name what cannot be undone.** Say exactly which commands erase or overwrite, and nothing more.
- **At most one encouragement per page, and it must be a fact.** "Most mistakes cost minutes" is a fact. "You are doing great" is not.
- **Fault lies with the guide.** If a step is unclear, the guide is wrong, not the reader.

## 4. Formatting

- Code blocks use `~~~bash` for commands you type and `~~~text` for output or paths.
- Commands are copy-pasteable: no `$` prompt, placeholders in angle brackets, one command per line unless they must run together.
- File paths, commands, aliases, settings and database names in backticks.
- Numbered `##` headings for steps. Keep heading text short and action-based.
- Relative links between pages. Link to upstream documentation instead of copying it.

## 5. Status and history do not belong in guides

A guide describes how things work now, not how it was tested or when a bug was fixed.

- Test history lives in one place: the test table of the relevant guide (section 7) and the detail in [ROADMAP.md](ROADMAP.md).
- A guide's status line is one sentence plus a link.
- Dates appear only where they matter to the reader (a version, a verified-on date).

## 6. Sources and licensing

- Do not copy text from other people's guides. Write it in your own words and link to the source.
- Everything here stays free: no paywalls, ads, affiliate links, donation requests or monetization of any kind.
- Never put credentials, personal data, real IP addresses or private hostnames in the repo. Use placeholders.

## 7. Saying what has been tested

Never claim more than was checked. For each tested item say where it ran:

- **sandbox**: an AI agent's or CI environment, usually with mocks;
- **Debian**: the maintainer's own machine, reported by the maintainer;
- **live**: real data on the real server.

Keep a short table (test, where, result) and a one-line list of what is **not** tested. An AI agent that could not run something says so. "Should work" is not "tested".

## 8. Scripts

- Start with a header comment: purpose, usage, safety design, and a one-line `STATUS` saying how far it is tested and where.
- `set -Eeuo pipefail`. Quote variables. Do not parse `ls`.
- A script that deletes or overwrites data must: show exactly what will be lost, require a typed confirmation (not y/N), make a verified safety copy first, and stop leaving everything unchanged if that copy fails.
- Never stop, kill or restart a service unless that is the script's stated purpose.
- Files private by default (`umask 077`) when they hold data or configuration.
- Output says what happened in words; colour only adds emphasis and is off when not a terminal or when `NO_COLOR` is set.
- Exit codes: 0 success, 1 error, 2 wrong usage; document any others.
- Every script has a test harness under `scripts/<game>/tests/`. Test failure paths, not only success. Where possible, break a rule on purpose in a scratch copy and confirm the tests fail.
- Real-database tests run only against a throwaway instance, never the live one.

## 9. Rewriting an existing page without losing content

Before changing a page:

1. List every command and code block in the old page.
2. Rewrite.
3. List them again. Every command must be present, or removed on purpose with the reason in the commit message.
4. Every warning's fact (what is lost, what breaks) must survive, shorter if possible.
5. Check that each link and command still matches the current scripts.

One page per commit, so a rewrite can be reviewed and reverted on its own.

## 10. Commits

- One logical change per commit. Subject in the imperative, under about 70 characters.
- The body says why, and what was and was not tested (section 7).
- Do not describe unverified work as done.

## 11. Length

No hard limit, but a guide over about 2,500 words should be split. A prose paragraph over 100 words is almost always a status note or script internals that belong elsewhere.
