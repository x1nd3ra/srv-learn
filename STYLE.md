# Style guide

Use this guide when writing or reviewing documentation in `srv-learn`. Assume the reader knows how to use Windows and has never installed Linux, used a terminal, or hosted a game server. This applies from the introduction through first login and the first verified backup.

Use plain language. Include enough context for the reader to understand what they are doing and recognize the expected result.

## Choose the structure for the page

| Page | What it helps the reader do | Example |
| --- | --- | --- |
| Introduction | Decide whether to host the game. Explain what runs where, what the setup costs in time and upkeep, and what the walkthrough covers today. | [Introduction](docs/introduction.md) |
| Setup index | Choose a route, find the next chapter, and know the result to reach before continuing. | [Start here](docs/start-here.md) |
| Walkthrough | Complete a stage for the first time. State prerequisites, give the steps in order, and show how to check the result. | [Install Debian in VirtualBox](docs/debian/virtualbox.md) |
| Routine procedure | Repeat a specific task. State when to use it, what it changes, and how to check it worked. Offer a short version where it saves time for returning readers. | |
| Reference | Look up a setting, command, or symptom. Use a table when each row maps one item to a meaning or action. | |

## Explain each tool where it first matters

- Start with the reader's goal. Introduce the software name when you explain its job. For example, explain that SSH lets the Windows terminal send commands to Debian before asking the reader to connect.
- Carry forward what earlier stages taught. When a later page needs a reminder, give the detail the reader needs to proceed and link back for the full explanation.
- Use direct instructions and present tense. Use consistent names for the same machine, account, program, and file across pages. Use familiar words and define technical terms on first use.
- Keep paragraphs focused. Give each one enough space to explain its point. Use a list for parallel items and a numbered list for actions that must happen in order.
- Describe what the reader can observe. For example, “The terminal displays no characters while you type the password.” Put that explanation before the password prompt.

## Write steps the reader can follow

1. **Name the result and prerequisites.** At the top, say what the reader will have at the end and link to any earlier checkpoint they need.
2. **Give each step one goal.** Group related clicks or commands under a heading that names the action. Split the step where the reader has to make a decision or confirm a result before proceeding.
3. **Say where to act before showing the action.** Identify the machine, shell or console, account, and working directory where they affect the result. Label transitions between Windows PowerShell, the Debian console, and Debian over SSH. Distinguish shell commands from commands for the game server console.
4. **Explain decisions and risks before the action.** Tell the reader which value or device to choose and how to identify it. Put a **Warning** immediately before an action that can erase data, interrupt the server, or lock the reader out. State the consequence and what to check or preserve first.
5. **Show what success looks like.** Use a prompt, output line, screen label, or observable result. Show checks at points where further steps depend on success. End the chapter with a checkpoint and a link to the next stage where one exists.
6. **Give a recovery path.** Cover likely failures where they occur or link to an applicable troubleshooting section. Tell the reader when to stop and what output to save. Use a symptom and action table when readers need to look up several possible failures.

For a routine procedure, a familiar command can come immediately after its location and prerequisites. If the page includes a short version, point first-time readers to the full procedure. Carry over any prerequisite, warning, or check needed to run the short version safely. State the paste instructions before the block.

## Say what to paste together

- For a block with multiple commands, say whether to run each command separately or paste the entire block. Use separate commands when a step can prompt for input, when the reader must check a result before moving on, or when later commands depend on earlier ones succeeding.
- Mark a group of independent read-only checks **Paste the whole block** when readers can run them together. For commands run separately, tell readers to wait for the prompt to return and stop if a command fails.
- A Bash command continued with backslashes is one command. Tell readers to paste all its lines together. Keep prompts, output, and configuration examples separate from shell input.

## Format commands and examples

- Use fenced blocks marked `powershell` or `bash` for commands and `text` for output. Keep prompt characters out of copyable commands. Use separate blocks when the machine, shell, or account changes.
- Put commands, paths, settings, and literal example values in backticks. Use the installer or application’s exact wording for buttons and menu items.
- Mark values the reader must replace and explain where to find them before the command. Use a consistent example hostname and account within a walkthrough.
- Use relative links for pages in this repository. Link to upstream documentation for version-specific behavior or background detail. Summarize the details needed to complete the current step.
- Use sanitized examples for credentials, hostnames, addresses, configuration, and logs.

## Describe scope and verification

- State the route, versions, and environment when they affect the instructions. Label resource figures and timing from a single run as examples.
- Say what was checked and where it ran. Distinguish a walkthrough completed on a real host or VM from commands checked against source or documentation. If a test stopped at SSH login, report that checkpoint. Give first game login, second-PC play, and backup or restore checks their own status where relevant.
- Identify draft stages and unverified routes where they affect the reader’s plan. Keep detailed test history in review or planning notes.
- When a page uses a script, document what the reader runs and what it changes. Script implementation and test conventions belong in [server-lab](https://github.com/x1nd3ra/server-lab).

## Review before publishing

- Read the page in order as someone following it for the first time. Check that a reader can identify where to act, what to enter, what to expect, and when to pause.
- Check links, commands, UI labels, and examples against the versions or scripts named in the page. Record any verification gaps.
- When rewriting, compare the old and new procedures. Preserve prerequisites, commands, warnings, success checks, and recovery steps that still apply. Explain intentional removals in the commit or review.
- Keep commits focused. Use an imperative subject and record what was checked when that information helps review.
