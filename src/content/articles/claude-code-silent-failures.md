---
title: "Twenty Claude Code sessions, three silent failures"
description: "Run a dozen or two Claude Code sessions and three things go wrong without a sound: sessions die, agents wait on hung commands, what the agent learns about your project stays hidden. Three small plugins, how to use them, how they work."
date: 2026-12-09
draft: false
image: /articles/claude-code-silent-failures.jpg
imageAlt: "How stallwatch decides: an agent quiet for 3 minutes has its processes probed twice, 10 s apart, with no model; if anything moved it is busy and looked at again in a minute; if nothing moved, a read-only Haiku checker reads the conversation (about $0.003); fine means check again later, backing off, at most 20 checks; stalled means stallwatch barges in and tells the agent what it saw, even mid-turn"
repo: /repos/#session-sentinel
---

Run a dozen or two Claude Code sessions at once, and three things go wrong without a sound:

- **The machine reboots or runs out of memory.** Which sessions were mid-task? Claude Code can't tell you. A clean exit and a kill leave the same transcript.
- **An agent waits on a command that stopped doing anything.** A pipe nobody writes to, a background job that never reports. To Claude Code that looks like a long build, so the agent keeps waiting.
- **The agent learns your project, and you never see what it learned.** Its notes sit in a hidden folder in your home directory: not next to the code, not reviewed, not shared with your team or your other machine.

I wrote a small plugin for each.

## session-sentinel: find and restore crashed sessions

Reopen every session that died as a terminal tab, each in its own directory:

```
$ claude-resume-tabs --dry-run
2 tab(s) in a new window:
  54162fe3    23 turns  ~/work/notes
  2adf8ea2     8 turns  ~/work/infra
$ claude-resume-tabs
```

Narrow it down:

```
$ claude-orphans --this-boot              only what died since the last reboot
$ claude-orphans --cwd ~/work/infra       one project
$ claude-resume-tabs --from picked.json   your own list of sessions instead
```

Or just list them, with how each one died:

```
$ claude-orphans
2 session(s) started but never closed cleanly (tracking since 2026-07-01)

  Killed by reboot at 2026-07-16 01:25
    ff306034  2026-07-16 01:21    3.9M   61 turns  ~/work/api-server

  Died mid-boot (crash / kill -9 / OOM / terminal closed)
    5ca8a8a6  2026-07-20 19:09    5.3M   48 turns  ~/work/infra

Resume:  cd <cwd> && claude --resume <session-id>
```

## stallwatch: nudge agents stuck on a hung command

When an agent is waiting on any shell or monitor which has no activity, stallwatch doesn't let the agent stay stuck for hours.

How it decides:

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 470" role="img" aria-labelledby="swt swd" style="max-width:100%;height:auto;font-family:ui-sans-serif,system-ui,sans-serif">
  <title id="swt">How stallwatch decides</title>
  <desc id="swd">An agent quiet for three minutes is probed: two readings of its processes ten seconds apart. If anything moved, it is busy and no model is called. If nothing moved, a read-only checker on Haiku reads the conversation. If it says stalled, stallwatch barges in and tells the agent, even mid-turn; otherwise stallwatch looks again later.</desc>
  <defs>
    <marker id="swa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--muted,#5d6b78)"/>
    </marker>
  </defs>
  <style>
    .box{fill:none;stroke:var(--rule,#d3dde4);stroke-width:1.5}
    .key{fill:none;stroke:var(--link,#2c6e84);stroke-width:2}
    .t{fill:var(--ink,#17212b);font-size:17px;font-weight:600}
    .s{fill:var(--muted,#5d6b78);font-size:14px}
    .l{fill:var(--muted,#5d6b78);font-size:13px;font-style:italic}
    .a{stroke:var(--muted,#5d6b78);stroke-width:1.5;fill:none;marker-end:url(#swa)}
  </style>
  <rect class="box" x="40" y="20" width="300" height="56" rx="10"/>
  <text class="t" x="190" y="54" text-anchor="middle">Agent quiet for 3 minutes</text>
  <path class="a" d="M190,76 V108"/>
  <rect class="key" x="40" y="110" width="300" height="76" rx="10"/>
  <text class="t" x="190" y="140" text-anchor="middle">Probe its processes</text>
  <text class="s" x="190" y="164" text-anchor="middle">two readings, 10 s apart, no model</text>
  <path class="a" d="M340,148 H418"/>
  <text class="l" x="379" y="139" text-anchor="middle">moved</text>
  <rect class="box" x="420" y="110" width="260" height="76" rx="10"/>
  <text class="t" x="550" y="140" text-anchor="middle">Busy</text>
  <text class="s" x="550" y="164" text-anchor="middle">look again in a minute</text>
  <path class="a" d="M190,186 V238"/>
  <text class="l" x="200" y="216">nothing moved</text>
  <rect class="key" x="40" y="240" width="300" height="76" rx="10"/>
  <text class="t" x="190" y="270" text-anchor="middle">Read-only checker</text>
  <text class="s" x="190" y="294" text-anchor="middle">Haiku reads the conversation, ~$0.003</text>
  <path class="a" d="M340,278 H418"/>
  <text class="l" x="379" y="269" text-anchor="middle">fine</text>
  <rect class="box" x="420" y="240" width="260" height="76" rx="10"/>
  <text class="t" x="550" y="270" text-anchor="middle">Check again later</text>
  <text class="s" x="550" y="294" text-anchor="middle">backing off, at most 20 checks</text>
  <path class="a" d="M190,316 V368"/>
  <text class="l" x="200" y="346">stalled</text>
  <rect class="key" x="40" y="370" width="300" height="76" rx="10"/>
  <text class="t" x="190" y="400" text-anchor="middle">Tell the agent what it saw</text>
  <text class="s" x="190" y="424" text-anchor="middle">barges in, even mid-turn</text>
</svg>
</figure>

As long as the processes show any work, no model is called. The checker is there for what processes can't tell: a deliberate `sleep 900` is not a stall, and only the conversation knows that. It can only read, and every call it makes passes a gate that refuses anything else. On "stalled" it barges in and tells the agent what it saw, even mid-turn. The command the agent waited on keeps running in the background. Nothing is killed, unless you allow it to stop stalled subagents.

The commands are for when you want to look or tune it:

```
/stallwatch                      what it watches, checks done, tokens used
/stallwatch off                  stop watching in this conversation
/stallwatch set quiet_secs 60    look sooner (default: 3 minutes)
/stallwatch off --global         switch it off everywhere
```


## memory2wiki: agent memory as a GitHub wiki

While it works, Claude Code writes notes about your project: how to build it, what failed last time, what was decided. It keeps them in a folder in your home directory. memory2wiki moves them into the project's wiki:

- **Common.** Every GitHub repository can have a wiki (private ones on a paid plan), and few use theirs.
- **Visible.** The notes are wiki pages next to the code, not files in a dot-folder. Everyone on the project can read them, and every machine with memory2wiki loads the same ones.
- **Readable.** Open the wiki in the browser and see what the agent believes about your project. Fix a wrong note there, and the agent loads the fixed one at its next session start.
- **Separate.** The wiki is its own git repository. Notes never show up in your branches, diffs or pull requests, and they stay the same whichever branch you are on.

How it works:

- **Session start:** it pulls the wiki, and the wiki's `memory/` folder is the folder Claude Code reads its memory from.
- **End of each turn:** if memory changed, it commits, merges and pushes.
- **Two machines change the same note:** both lines are kept. No conflict markers, no waiting for a human.
- **Offline:** commits wait, and go out with the next run that reaches the wiki.
- **Transcripts** never leave the machine.

How to apply it to a project:

1. **Use a private repository.** On GitHub the wiki of a public repository is public, history included. memory2wiki checks this at every session start and does nothing for a public repo, unless you opt in with `git config memory2wiki.allowPublic true`.
2. **On GitHub, enable the wiki and create any first page in the browser.** GitHub creates the wiki's repository only then, so nothing is pushed before you've done it.
3. **Install it in that repository only:** choose the local scope.
4. **From the next session start,** the agent's memory is in the wiki.

## Installation

```
/plugin marketplace add cycanics/session-sentinel
/plugin install session-sentinel@session-sentinel

/plugin marketplace add cycanics/stallwatch
/plugin install stallwatch@stallwatch

/plugin marketplace add cycanics/memory2wiki
/plugin install memory2wiki@memory2wiki        (choose the local scope)
```

- session-sentinel: Linux and Python 3; tabs need GNOME Terminal.
- stallwatch: Claude Code 2.1.326 or later; Linux, macOS tested in CI only.
- memory2wiki: bash and git 2.35 or later; tested on Linux.

Details and limits: [session-sentinel](/repos/#session-sentinel), [stallwatch](/repos/#stallwatch), [memory2wiki](/repos/#memory2wiki).
