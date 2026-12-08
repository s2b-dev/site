---
title: Troubleshooting
description: Common problems and how to resolve them.
sidebar:
  order: 1
---

Most problems come down to one of a few causes: the provider can't be reached,
the index isn't what you think it is, the agent lacks a tool, or a note is being
filtered for privacy. The sections below are organised by what you're seeing
rather than by cause, so start from the symptom.

## Before you start: the Troubleshooting tab

The plugin's **Troubleshooting** settings tab has what you need to look into a
problem, or to report one:

- **Copy diagnostics** shows a report of your setup: plugin and Obsidian
  versions, platform, other enabled plugins, your providers and models, the
  index, and the plugin's recent warnings and errors. Nothing is copied until
  you click Copy in that preview. It never includes API keys, endpoint
  addresses, or note content, but an error message can mention a note's path,
  so read it before you post it anywhere public.
- **Verbose logging** writes detailed debug output to the developer console
  (`Ctrl`/`Cmd` + `Shift` + `I` on desktop) as `[S2B]` lines. You rarely need
  it: warnings and errors are logged and land in Copy diagnostics either way.
  Turn it on when a section below or a maintainer asks for it, and off again
  afterwards.

Two more things live on that tab, worth knowing before you need them:

- **Clean up plugin data** deletes plugin settings and generated index data.
  Your secrets, skill files, and chat files inside the vault are **kept**. This
  is the "start clean without losing my work" button.
- **View existing issues** and **Open new issue** go straight to the tracker,
  for when nothing on this page fits.

Then jump to whichever section matches your symptom.

## The agent won't respond

### No model configured

The agent needs a chat model. Search and the graph don't, so if those work and
chat doesn't, this is almost always why. See
[Connecting a provider](/start/providers/).

### Authentication failures

An invalid or expired key surfaces as an auth error naming the provider. Re-add
the key in the provider's settings. Keys live in Obsidian's secret storage, so
re-pasting is the fix. Editing the config file won't help, since it only holds
a reference.

Also check the account itself: a valid key with no credit produces an auth-class
error, not a billing message.

### Rate limits

Chats run in parallel, so several at once against the same cloud account can
trip your provider's rate limit, as can a large embedding run competing with
an active chat.

Stagger the chats, or split the work across two providers: a local model for
routine questions and a cloud model for the heavy one. The status bar shows a
chip per running chat, which is the quickest way to see how many are actually
in flight.

### Connection failures

An endpoint error means the request never got a usable response. For Ollama and
oMLX, confirm the server is actually running and the base URL matches
(`http://localhost:11434` is Ollama's default).

Every request through the plugin has a **60-second ceiling**. Past that it fails
rather than hanging. An unreachable host used to leave indexing frozen with
Cancel unable to stop it. If you see timeouts against a remote endpoint, the
endpoint is accepting connections but not answering.

Note that provider SDKs retry internally with backoff, so a dead host can take
several multiples of 60 seconds before the error reaches you.

### Model not found

The model id no longer exists at that provider, or was never available on your
account. Re-select it from the model list rather than typing it.

### Streaming problems

Some endpoints, proxies especially, accept a streaming request and then fail
before responding. The plugin detects this and re-runs that turn buffered, so
the reply arrives all at once instead of token by token. The fallback is per
run, not remembered: the next message tries streaming again. If responses
appear complete but never stream, this is usually why.

## Search returns nothing useful

### Semantic search isn't running

Semantic retrieval needs an embedding model. Without one, only the lexical path
runs, which is fine, but it matches words rather than meaning.

If the agent reports that semantic search is unavailable, that is authoritative
and won't change mid-conversation. Configure an embedding model under
**Settings → Smart Second Brain → Search → Embedding indexes**.

### The index is incomplete

The first build runs in the background with a progress notice. Large vaults
take a few minutes. After that it is incremental. If PDFs are switched on under
**Indexed content**, they are indexed last and counted on their own
(*PDFs 3/20*): a long PDF can take as long as hundreds of notes.

The **indexing report** tells you what was skipped and why:

| Reason | Meaning |
| --- | --- |
| `excluded` | Not an indexable file type |
| `privacy` | Private note, untrusted provider (see below) |
| `too-large` | Exceeded the content budget |
| `not-indexed` | Not yet processed |
| `read-error` | The file couldn't be read |
| `embed-error` | The provider failed to embed it |

A wave of `embed-error` entries points at the provider, not the vault.

### Notes are missing on purpose

The agent folder (`Agents/` by default) is excluded from indexing, search, and
the graph. Images are indexed by **title only**. So are PDFs, chats, and data
files (`csv`, `json`, `yaml`) unless you switch their group on under
**Settings → Search → Indexed content**. See
[Indexed content](/search/#indexed-content).

### The results are just weak

Long notes covering several topics retrieve badly, because an embedding
averages everything it's given. A note covering four subjects scores roughly
half as well on any one of them as a focused note would. Splitting on headings
helps. The plugin chunks by heading for exactly this reason.

## The agent can't do something

### The tool isn't attached

A built-in tool is bound only when an **enabled skill** attaches it via
`allowed-tools`. If the agent says it can't search or can't write notes, check
that the relevant core skill (`explore-vault`, `manage-notes`, `web`) is enabled
for that agent.

### A tool override vetoed it

Even with a skill attaching it, the agent-level **Tools** modal can veto a tool.
Open the Agent editor → General → Tools and check the switch.

### Memory isn't working

Memory has no toggle. An agent uses it as long as the `# Memory` section is
still in its `AGENT.md`. If it never reads memory, open that note from the Agent
editor's **System prompt** row and check the section is there.

If it reads memories but never records any, it lacks `manage_notes`: enable the
`manage-notes` core skill for that agent and check the Tools modal hasn't vetoed
the tool. See [Memory](/agents/memory/).

### It says it edited a note, but nothing changed

It didn't edit anything. Note writes are **staged for review**: they appear as
an inline diff and apply only when you accept them. Use **Next pending change**
and **Previous pending change** from the command palette to step through the
queue.

The agent is instructed never to claim a change was applied, but models do
sometimes say it anyway.

## A note is being withheld

If a read returns "private" or a note never appears in results, the privacy
filter is blocking it for an untrusted provider.

Check two things in order:

1. **Is the note actually private?** The two vault modes invert the test. In
   *private by default*, a note is private unless listed. In *public by
   default*, it's private only if listed.
2. **Is the provider trusted?** Only Ollama, oMLX and LM Studio default to trusted.
   Everything else, including a custom endpoint on your own hardware,
   defaults to untrusted until you say otherwise.

See [Trusted providers](/privacy/trusted-providers/).

## MCP tools don't appear

**Local command (stdio) servers can't be added.** The plugin only connects
over HTTP and never launches processes, so a config with a `command` is
refused when pasted. Run the server behind an HTTP bridge and use its URL
instead. See [MCP servers](/agents/mcp/).

Otherwise, the handshake failed. Turn on verbose logging and look for the MCP
initialization lines. Failed handshakes aren't cached, so the retry happens on
the next run. You don't need to restart Obsidian.

## Mobile

**A BRAT update didn't take effect.** Fully quit and reopen Obsidian. A plain
reload keeps the cached plugin code.

**Things are slower.** Embedding and graph work are genuinely heavier on a
phone. Consider indexing on desktop against a synced vault.

## Nothing above helped

Search the
[existing issues](https://github.com/s2b-dev/smart-second-brain/issues) before
opening a new one. The bug report form asks for two things: what happened (what
you did, what you expected, what you saw instead, and a screenshot if you can),
and the output of **Copy diagnostics**. If the plugin doesn't load at all, paste
Obsidian's own *Show debug info* from the command palette instead.
