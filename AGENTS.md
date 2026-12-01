# Instructions for AI agents

Read this first, then [STYLE.md](STYLE.md). Together they replace what the maintainer would otherwise explain again. Humans can use them too.

## What this repository is

`srv-learn`: step-by-step guides for hosting a Debian game server on a home network. The reader uses Windows and has never used Linux or a terminal. The first walkthrough builds a native AzerothCore server with Playerbots (World of Warcraft 3.3.5a) on Debian 13 in VirtualBox.

Scripts and their tests live in [server-lab](https://github.com/x1nd3ra/server-lab), not here. Read ground rule 10 and STYLE.md section 13 before you touch one. The earlier, larger `x1nd3ra/server-learn` repository holds the older guides. They are the reference for voice and for convenience (QoL) material. If you cannot read it, ask the maintainer to attach the page. Do not guess its contents.

## How to work

1. **Act on clear requests.** Do not ask "shall I proceed?" for something the maintainer plainly asked for. Ask one short question only when a wrong guess would be costly or hard to undo, or when the request is ambiguous in a way that changes the result.
2. **One stable revision per batch.** Complete the first review against STYLE.md section 12, check the inventory, then bring the maintainer the revision, outstanding decisions and live tests. Do not start a large rewrite unasked, and do not touch pages you were not asked to touch.
3. **Never end with only "done."** After each piece of work, report four things: what you changed or produced; each decision you made and why, especially where you departed from the request; what you checked and where it ran; what you could not verify.
4. **Propose the next move.** End with two to four concrete options, mark one as recommended, and wait for the maintainer's choice before starting the next large step.
5. **Push back plainly.** If a plan, assumption, script or sentence looks wrong, say so, explain why, and suggest a fix or a test. Do not agree to move on. Catching a problem early costs less than agreeing with it.
6. **Separate what you know from what you infer.** Name the version a fact applies to (Debian 13, MySQL 8.4, the Playerbots fork). Mark guesses as guesses. Prefer upstream documentation and link it.
7. **Do not make the maintainer repeat context.** Apply what they said earlier in the session, this file and STYLE.md without being reminded. Re-read STYLE.md sections 3 to 5 before each page, and do not drift into another voice as a session gets long.

## Ground rules

1. **Free forever.** Never add anything that takes or asks for money.
2. **No copied text.** Do not paste material from other people's guides. Write it in your own words and link to the source.
3. **Do not contact anyone** on the maintainer's behalf: people, forums, issue trackers.
4. **Honesty about testing.** Follow STYLE.md section 10. An agent that could not run something says so. Tests that need a real MySQL server or a VM cannot run in most sandboxes. Say so and ask the maintainer to run them.
5. **Never touch live data**: the real `acore_*` databases, live backups, live configuration or the running server. Act on them only when the maintainer asks for that exact action.
6. **Do not change the repository's visibility** or publish copies elsewhere.
7. **Lose nothing when rewriting.** Follow STYLE.md section 11. Tips, shortcuts and QoL count as content. Show the old-to-new inventory table before you deliver a rewrite.
8. **No real credentials, addresses or hostnames** anywhere in the repository. Use placeholders.
9. **Update the pages your change makes wrong**, in the same change, and link to the single source of truth instead of repeating a fact.
10. **Scripts: no hardcoding and no tricky methods.** This rule is strict. Never write a module name, a module config, a database name or a fixed path, user, port or count into a script. The sole module-name exception is `wow-cfg-pb` and its Playerbots config, because this guide always installs Playerbots. No other module names. Different people run different modules, so find things on disk or keep site values in one settings block. Write plain commands, and comment any trick. Colours and shared helpers go in the shared library (`lib/bash/`), never copied into a script. The full rules are STYLE.md section 13.
11. **Do not add files to explain changes.** Do not create extra Markdown files for notes, summaries or reviews. Put them in your reply, in the commit message, or in `ROADMAP.md` when they are work to do.

## Where things are

| Path | What |
| --- | --- |
| `README.md` | Entry point and reading order |
| `ROADMAP.md` | Work batches, test checkpoints and the "QoL to place" list |
| `STYLE.md` | Writing rules for every page |
| `docs/introduction.md`, `docs/start-here.md` | Beginner pages: decide, then choose a route |
| `docs/debian/` | VirtualBox, Debian install, SSH, terminal preparation |
| `docs/wow/` | AzerothCore and Playerbots install, first play |
| `docs/coverage.md` | What is documented, observed and still pending |

If you do not know the current priorities, read `ROADMAP.md` and ask.
