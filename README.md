<div align="center">
  <img src="https://raw.githubusercontent.com/JoeCardoso13/JoeCardoso13/main/assets/under-construction.svg" alt="Under Construction" />
</div>

---

# Conversation Tree

A visual tool for Claude Code addicts who treat their chat sessions as a living workspace — not a disposable scratchpad.

## The Idea

Every Claude Code session has a hash. Every `/compact` potentially spawns a new one. Over time, a developer accumulates a sprawling graph of conversations — context-rich threads they started, paused, and never found their way back to.

Conversation Tree makes that graph navigable. A node-based UI where each node is a session hash, edges represent how sessions branched off each other, and picking up an old thread is a single click.

The `/compact` command becomes a first-class action in the interface — a way to deliberately "grow" the tree, trimming a heavy session into a leaner continuation while preserving the lineage.

## What It Looks Like

```
[session: a3f9c]──/compact──[session: b71d2]──/compact──[session: e04a1]
       │
       └──(new direction)──[session: 9c3f0]
                                  │
                             (abandoned?)
```

Each node shows: timestamp, project context, a one-line summary. Click to resume. Branch deliberately. Never lose a thread.

## Open Questions

- Does `/compact` actually produce a new session hash, or does it mutate the existing one? This is load-bearing for the whole data model.
- How accessible is Claude Code's session history programmatically? The UI is only as good as the data it can read.

## Target User

A developer who lives in Claude Code, runs multiple parallel sessions, and has felt the frustration of a great conversation disappearing into the void.
