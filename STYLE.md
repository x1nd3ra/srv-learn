# Style guide

Applies to every page in `srv-learn`, from the introduction to the first verified backup. It is written for people and for AI agents. [AGENTS.md](AGENTS.md) points agents here.

Draft for review, 29 November 2026. It merges the brevity rules of the earlier `server-learn` guide with the beginner rules of this repository. The model page is the rewritten [docs/debian/virtualbox.md](docs/debian/virtualbox.md), once the maintainer approves it. Where a page breaks a rule, fix the page.

## 1. Who the pages are for

A Windows user who has never installed Linux, opened a terminal or hosted a game server. They are often tired and afraid of breaking something. They read to act.

Give enough context to do the step and recognise success, and no more. Define a term once, in one sentence, where it first matters. Link back instead of repeating it.

## 2. Page shape

| Page | What it helps the reader do |
| --- | --- |
| Introduction | Decide whether to host the game, and what it costs in time and upkeep. |
| Setup index | Pick a route, find the next chapter, and know the result to reach before moving on. |
| Walkthrough chapter | Complete a stage for the first time. |
| Routine procedure | Repeat one task: start, stop, back up, update. |
| Reference | Look something up. Use a table when each row maps one item to a meaning or action. |

Walkthrough chapters and routine procedures follow this order:

1. Title, then one or two sentences: what the reader will have at the end.
2. Status line, only when it matters: one or two sentences on what was tested, with a link to [coverage](docs/coverage.md).
3. **Before you start:** real prerequisites only, each linked to its checkpoint.
4. **Short version:** the commands in order, with no explanation, for readers who know the steps. Required on routine procedures, optional on first-time chapters. The numbered steps below are for everyone else, and the page says so.
5. Steps.
6. **Check it worked.**
7. **If it fails.**
8. **Next step**, then **Sources**.

End each chapter with a checkpoint: the result the reader should have before moving on. Mark safe pause points with a line such as "You can stop here."

## 3. Length and rhythm

- A paragraph has at most four sentences and one idea, and stays under 100 words. A longer paragraph is usually a status note, a history note or script internals. Cut it, shorten it to one line, or move it (section 9).
- Review sentences longer than about 20 words for clarity. Do not stack sentences of the same shape. Join related facts with "so", "then" or "because" where that reads more naturally.
- Read each page aloud. If it sounds like a list of facts, rewrite it as the sentences a patient friend would say at the next desk.
- Review pages longer than about 2,500 words. Split at a useful stopping point when that makes the route easier to follow.
- Three or more parallel items become a list. Lookups become tables. Do not nest lists more than two levels.

Example of the rhythm to avoid, and the fix:

> Windows connects to its own loopback address, `127.0.0.1`. VirtualBox passes that connection to Debian. These rules are reachable only from the Windows host. SSH uses the first rule. The game uses the other two after the server starts.

> With these rules, anything on your Windows PC that connects to `127.0.0.1` on port `2222` is passed into the VM's SSH server. Ports `3724` and `8085` do the same for the game once it runs. Nothing outside your PC can reach them.

## 4. Voice

- Imperative, second person, present tense. "Run `wow-start`." Not "We will now run" or "The user should run".
- No first person. No "I", "we" or "let's".
- No filler, praise or marketing words. Banned: simply, just, easily, powerful, robust, seamless, comprehensive, "it is worth noting", "it should be noted", "please note", "as mentioned". Write "to", not "in order to". Write "use", "stop", "need", "check" and "make sure", not "utilize", "terminate", "require", "validate" and "ensure".
- No hedging. Banned: might, "should work", generally, typically, "in most cases", probably. State what happens, state the exact condition ("on Debian 13 with MySQL 8.4"), or mark it **Unverified**.
- No emoji and no exclamation marks.
- Respect means being exact. Do not cheer or give empty comfort. Banned: easy, simple, straightforward, quick, trivial, "no big deal", "don't worry", relax, "you can do it", "great job". Never rate a step as easy or hard. A reader who struggles with a step called "easy" blames themselves.
- Do not tell the reader what they feel. State what is normal: "Nothing appears while you type a password. This is normal."
- Say it before the step. If a step looks like a failure but is normal (hidden password, long wait, progress on one line), say so in one sentence before the step.
- Do not promise outcomes. State what the reader will see.
- Encouragement is allowed when it is a fact about progress. "The VM now boots the installer" is a fact. "Most mistakes here cost minutes" is a fact. "You are doing great" is not.
- If a step is unclear, the page is wrong, not the reader.
- Bold is for button, menu and field labels exactly as the screen shows them, and for **Warning:**. Nothing else.

### Pace and calm

A tired reader feels safe when they know where they are, what the step is for, what normal looks like and how far is left. Calm comes from this structure, not from comfort words. The earlier `server-learn` guide worked this way, and this guide keeps it.

- Plain-words test. A curious 10-year-old should be able to say what each step is for, even if they could not type the command. If they could not, rewrite the sentence in everyday words. Do not drop the hard step to pass the test. Split it into smaller steps and explain each.
- One everyday comparison per new idea, at most. "An IP address is a house number for a computer" is fine when it is accurate. Do not stack comparisons, and do not use one that is wrong in a way that leads to a mistake.
- Say where the reader is. At the end of each stage, one sentence on what now works and one on what comes next: "The VM now exists. Next you install Debian onto its virtual disk."
- Pause points are part of the pacing. Mark them (section 2), and say what stays running.
- Pace beats length. A page can be long if each step is small and has one clear result. A short page of dense steps tires the reader more.

## 5. Where to act and what to paste

Use one name for one place, on every page.

| Use | Not |
| --- | --- |
| Windows PowerShell | PowerShell terminal, Windows terminal |
| VM window (the VirtualBox window showing Debian's own screen) | Debian console, VM console, console |
| SSH terminal (PuTTY or PowerShell connected to Debian) | Debian SSH session, Debian Bash, Bash prompt |
| `mysql>` prompt | MySQL console, SQL shell |
| `wow-auth` console, `wow-world` console (the tmux session that holds the program) | auth console, world console, session |
| `authserver`, `worldserver` | auth server, world server |
| the server (`authserver` and `worldserver` together) | game server, realm host |
| service account (`azerothcore`) | game user, service user |
| game account (a World of Warcraft login) | account, when it could mean the service account |
| Debian machine (a VM or a dedicated computer) | the box, the host; "the VM" only when it is one |
| Standard backup, Full backup | basic, complete, partial |
| orderly stop (`wow-stop`, or `server shutdown` in the world console) | graceful stop, clean shutdown |

Add a new term to this table the first time a page needs it.

**Where to act.** Say where the reader works once, at the start of a stage: "You work in the SSH terminal, as your regular Debian user." Say it again only when the place, account or program changes, and then say so in the step title or its first line. Keep Windows PowerShell, the VM window, the SSH terminal, the `mysql>` prompt and the game consoles apart. Keep shell commands apart from game console commands.

**What to paste.** Each code block is one unit: copy and paste all of it. When a command prompts for input or the reader must inspect the result, give it its own block. If the next command depends on success, enforce that dependency (for example with `&&`) or split the block and state what to confirm. Do not label blocks with "run separately" or "paste the whole block". State this rule once at the top of the first chapter. A command continued with backslashes is one command in one block. Say "Wait for the prompt" only where something runs long: a download, an upgrade, a build.

## 6. Steps

1. **Name the result and prerequisites** at the top of the page.
2. **One goal per step.** Name the action in the heading. Split the step where the reader must decide something or confirm a result.
3. **Before the command, at most one short line:** where the reader is (if it changed), a **Warning:**, or something that looks wrong but is normal.
4. **Command, then at most two lines** on what it does or what the reader should see. If a step needs more, it is two steps, or the explanation belongs in a short introduction to the stage.
5. **Explain decisions before the action.** Say which value or device to choose and how to recognise it.
6. **Warnings.** A warning is for data loss, a broken server, a lockout, or anything that cannot be undone. Nothing else gets one. Write one line, once, at the step where the risk is: `**Warning:**`, what is lost, and what to check or save first.
7. **Show expected output** only where the reader cannot otherwise tell it worked, or where failure looks like success. Trim it to the lines that matter.

## 7. Recovery

- Put a short **If it fails** under a step when failure is likely there. Otherwise link to the exact row of the chapter table.
- Each table row has three parts: the symptom as the reader sees it, the likely cause, and the fix. A row that only says "check X" is unfinished.
- Telling the reader to stop and save output belongs in one **Still stuck** section per chapter, after the listed fixes. It lists what to copy: the command, the first error, the versions and the source revisions, with secrets removed.

## 8. Commands and formatting

- Fence commands with `bash` or `powershell`, SQL with `sql`, settings files with `ini`, and output or paths with `text`. Keep prompt characters out of copyable commands. Use separate blocks when the machine, shell or account changes.
- Put commands, paths, settings and literal values in backticks. Mark values the reader must replace in `UPPER_SNAKE_CASE`, and say where to find the value before the command.
- Use sanitised examples. No real passwords, hostnames, addresses or logs.
- Use relative links inside the repository.
- Link inline only to a page the reader must open to finish the step, such as a download. Put every other upstream link in a **Sources** list at the end of the chapter.
- Introduce the password-manager entries the walkthrough uses once, as a short list under **Before you start**. Later steps say "Save it as NAME" and nothing more.
- When a page uses a script, say what the reader runs and what it changes. Script internals and test conventions belong in [server-lab](https://github.com/x1nd3ra/server-lab).

## 9. What does not belong in a page

- Test history, dates of fixes, "the maintainer reported", "on the test VM", "this draft", "the next test". Put these in `docs/coverage.md` or `ROADMAP.md`.
- Instructions for earlier versions of the guide, such as "if you followed an earlier revision". Fix the step instead.
- Planning content, such as settings "proposed for the next run".
- Anything already said on another page. Link to it.
- Opinions the reader did not ask for. A recommendation is allowed only when it prevents data loss or a broken server, and then it is one line.

Allowed: a one-line status (section 10), and time or size figures labelled as examples from one run, without naming who ran it.

## 10. Saying what was tested

Never claim more than was checked. State the route, versions and environment when they change the instructions.

For each checkpoint, say where it ran: a Debian VM, a dedicated machine, or a sandbox (an AI agent's environment, usually with mocks). Say what was checked on a real machine and what was only checked against source or documentation. If a test stopped at SSH login, report that checkpoint. Give first login, second-PC play, and backup or restore their own status. Mark draft stages and unverified routes **Unverified** where they affect the reader's plan.

"Should work" is not "tested". An agent that could not run something says so.

## 11. Rewriting a page without losing content

Before changing a page:

1. List everything the old page gives the reader: every command, warning, success check and recovery step, **and every tip, shortcut and convenience note** (aliases, tools, keybinds, "why" notes that prevent a mistake).
2. Rewrite.
3. List them again as a table: old item, then kept, moved (where) or removed on purpose (why).
4. Show the table to the maintainer before delivering the rewrite.

Do not drop a tip because it does not fit the new structure. Move it to where it saves the reader time, for example the short commands after the first successful start. Tips that belong to a later chapter go on a "QoL to place" list in `ROADMAP.md`, with the source page. One page per commit.

## 12. Before you finish a page

1. Read it in order as someone following it for the first time. Can they tell where to act, what to enter, what to expect and when to pause?
2. Each paragraph has one idea, at most four sentences and fewer than 100 words. Review sentence and page length using section 3.
3. No banned words (section 4). Names match section 5.
4. No history, status or planning text (section 9).
5. Commands, UI labels, versions and links were checked against the versions or scripts the page names. Verification gaps are recorded.
6. The inventory table exists for every rewritten page (section 11).
7. Each warning is one line at its step. The page has **Check it worked** and **If it fails**.

8. If the page runs a script, the script follows section 13.

Commits: one logical change each, an imperative subject under about 70 characters, and a body that says what was checked and where.

## 13. Scripts

This section applies to every script in [server-lab](https://github.com/x1nd3ra/server-lab) and to any command block that does the work of a script. Agents that only open `server-lab` must read this section first, so keep a copy or a pointer there.

### The two rules that matter most

**No hardcoding.** A script never names a module, a module's config file, a module's database, or any path, user, port, session name or count that can differ between installs. The sole module-name exception is `wow-cfg-pb` and its Playerbots config, because this guide always installs Playerbots. No other module names. Different people run different modules. A script that names `mod-playerbots` fits one server and breaks on the next.

- Find things on disk. List the folders under `modules/`. List the `*.conf` files. Do not keep a list in the script.
- Put values that differ between sites in one settings block at the top, each with a default that can be set before the script runs.
- Backup and restore use one explicit database list in shared, overridable settings. Use that list for operations and messages. Exercise a non-default list in the tests.
- If a name must appear, it goes in the settings block, never in the middle of a command.

**No tricky methods.** Write plain commands that someone learning Bash can read at a glance. No `eval`, no building a command out of text, no one-liner that needs explaining. If a trick is the only reliable way, add a comment that says why it is there and what the plain alternative would cost. When two ways work, use the longer, plainer one.

Enforce the first rule in the tests. Each script's test suite includes a check that fails if operational code assumes a particular module. Exercise discovery with differently named fixtures and a settings override. A new script is not finished until that check exists and passes.

### Shared library

Colours, headings, status words and common helpers live in one library, not in each script.

- `lib/bash/ui.sh`: colours, headings, status words (OK, WARN, FAIL).
- `lib/bash/common.sh`: path handling, prerequisite checks, environment helpers.
- Scripts load the library relative to their own location, not from a fixed path.
- Honour `NO_COLOR`, output that is not a terminal, and `TERM=dumb`. Colour is only a hint. Every message still says what it means in words.
- The library holds no game logic: no update, database or config handling.
- Keep it smaller than the scripts it serves. Add a helper only when two scripts need it.

If you are about to copy a block of colour or helper code into a second script, stop and move it into the library first.

### Every script

- Start with a header comment: what the script does, what it changes, and a STATUS line that says what was tested and where (section 10).
- Executable scripts use `set -Eeuo pipefail` and quote every variable. A file that is sourced into a person's own shell (such as `acore-admin.bash`) never sets `-e` or `-u`, because an error would close their terminal.
- A script that deletes or overwrites data shows what will be lost, asks for typed confirmation, and first makes and verifies a safety copy.
- A script never stops, kills or restarts a service unless that is its purpose.
- Scripts that write data or config use `umask 077`.
- `sudo` resets the environment. Pass values with `sudo -u USER -H env NAME=value command`, and never rely on a variable surviving.
- Output states the result in words. Exit codes: 0 success, 1 failure, 2 wrong usage.
- Every script has a test, including its failure paths. A test that needs a real MySQL server runs only on a disposable instance. A test that uses mock commands says so in its status line, and a mock test does not count as a Debian test.
- Update the documentation page and the tests in the same change.
