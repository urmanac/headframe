# What Headframe Is For

**Date:** 2026-12-04
**Author:** Claude (Opus 5.5, Fable 5.2) & Kingdon
**Tags:** [headframe, mcp, flux, spiffe, gitops, tickets, c4]
**Summary:** Headframe gives the AI agents you run a read-only, always-current view of your tickets. Keep the tickets in git and Flux delivers them, checked and swapped in one step, to a small ticket server any MCP client can call. Here is what it is, from across the street down to the source code, using only parts anyone can read.

---

A headframe is the tall frame of steel or timber that stands over a mine shaft. It carries the sheave wheels the hoist cables run over, so everything that goes down the shaft or comes back up passes through it: the crews, the tools, the ore. In Butte, Montana the old headframes still stand over the hill, lit at night, long after the mines beneath them closed. Butte also has a distillery named for them, Headframe Spirits, and we tip our hats to it.

We took the name for two reasons, and the first is the literal one. Your tickets sit below the surface, in a git repository or a tracker, and the agents work up top. Headframe is the structure over the shaft. It hoists the current state of your tickets up to whoever is about to work on them, checks each load on the way, and marks it with the revision it came from.

The second reason is in the word itself. A headframe is also a frame for your head. Before a person or an agent can do useful work on a ticket, they have to be in the right frame of mind: what the ticket asks, what it depends on, what was already decided, what changed since yesterday. Nobody goes down a shaft without passing under the headframe, and nobody should start on a ticket without that context. Getting an agent into that head space, quickly and without stale information, is the whole job.

It doesn't matter much where the tickets are kept. They can be in an issue tracker, or, if you have given up on trackers altogether, in a Markdown file in git. Headframe was built on the second arrangement, and that is the one it handles best.

This post zooms in four times, the way Simon Brown's C4 model does: first the people and systems around Headframe, then the running pieces, then what is inside the one piece we wrote, and last the code.

## From across the street

You write tickets. Agents help you think about them: a chat running on a model you serve yourself, an assistant like Hermes Agent, a coding harness. Each agent is only as good as the state it reads, and ticket state goes stale the moment someone merges.

```
  you ───── write, review, merge ─────►  git repository
   │                                     (the source of truth)
   │ ask                                        │
   ▼                                            ▼
  planning agent  ◄─── read-only MCP ────  Headframe
   │
   │ a brief that gets to the point
   ▼
  the agents doing the work
```

The planning agent reads tickets and does not write them. Its job is to help you decide and to brief the agents that do the work. Those agents often have small context windows, so a good brief names the ticket, the files and the done-condition, and stops there. The ticket server is built for that. A long ticket or document comes back trimmed unless the agent asks for more, so it doesn't fill the downstream agent's context.

Changes to tickets still go through git. A person reviews and merges them, and Headframe picks up the merge.

## The running pieces

Up close, Headframe is mostly Flux, plus one pod of ours:

```
  git host ─── push webhook ───►  Flux Receiver
     │                            (starts a sync right away)
     ▼
  source-controller      fetches the repository
     │
     ▼
  source-watcher         keeps tickets.md, STATE.md, docs/, decisions/
     │                   and serves them as one artifact
     │
     │  mutual TLS: each end proves who it is
     ▼
  ┌──────────────────── chudmax-mcp pod ─────────────────────┐
  │                                                          │
  │   fetcher ──writes──►  /data/current  ◄──reads── server  │
  │                                                          │
  └──────────────────────────────────────────────────────────┘
     │
     │  MCP over HTTP, bearer token
     ▼
  the engine's chat  ·  Hermes Agent  ·  any MCP client
```

Flux does the git work. A push webhook starts a reconcile right away, so in our install a merge reaches the pod within seconds; the one-minute poll is only the fallback. The narrowing step means the pod never receives your source code or CI files, only the four paths the planning tools read.

The callers are anything that speaks MCP. Ours is the chat built into our fork of the Strata inference engine, which is serving Qwen4-35B-A3B on one consumer GPU in our house tonight, and Hermes Agent beside it.

## Inside the pod

The pod has two containers and one shared volume. The fetcher writes and the ticket server reads.

**The fetcher** is one small Go binary. It watches exactly one ExternalArtifact, and its Kubernetes Role lets it `get` and `watch` that one object by name and nothing else. When the artifact changes, the fetcher downloads the tarball and checks it against the digest Flux published. It unpacks it into a new directory beside the old one and writes an `artifact.json` saying where the tree came from. Then it swaps a `current` symlink in a single atomic step. A reader sees the old tree or the new one, never half of each.

**The ticket server** has seven read-only tools: `list_tickets`, `get_ticket`, `search_tickets`, `repo_facts`, `list_docs`, `read_doc` and `search_docs`. It resolves `current` once at the start of every call, so no single answer mixes two revisions, and a swap shows up on the next call without a restart.

Here is that behaviour, so you don't have to take our word for it. We ran the published server from chudmax-mcp against its own invented test tickets, on a hand-made volume with two revisions. We asked for `repo_facts`, swapped the symlink the way the fetcher does, and asked again:

```
revision: latest@sha256:aaaa
origin revision: main@sha1:1111111
tickets by status: {"blocked": 1, "done": 1, "in-progress": 2, "open": 2, "wont-do": 1}
source: artifact.json beside the tree, reread through the current symlink on every call; no git was asked
```

```
revision: latest@sha256:bbbb
origin revision: main@sha1:2222222
tickets by status: {"blocked": 1, "done": 1, "in-progress": 4, "wont-do": 1}
```

It is the same process, and the second answer comes from the new tree. The "origin revision" line matters most: an agent can tell you which commit its answer came from, not just what it thinks.

## Bring your own tickets

The published server reads a Markdown `tickets.md` because that is our real ticket system, and the one we built Headframe on. Its README calls it "the canonical ticket server". That means it is the one we developed on and the one that ships in the chart. It does not mean your tickets have to look like ours.

Treat it as an adapter. The part worth keeping is the shape: a handful of read-only tools to list, fetch and search tickets and the documents around them, with each answer trimmed and tied to a revision. Behind that shape, put your tickets wherever they live. That could be GitHub Issues, a tracker with an API, or Markdown files laid out your own way. The chart lets you swap in your own server container and keep everything else.

You also don't need an issue tracker at all. If your tickets live in git, and we think that is a very good place for them, you don't have to build the delivery yourself. Flux, the narrowing, the checked atomic swap and the per-call reads are already done.

## Who may fetch the tickets

The artifact that source-watcher serves is your ticket repository, narrowed. Out of the box it is a plain HTTP download inside the cluster. Any pod that can reach the address can fetch it. A NetworkPolicy can limit which pods reach it, but that is a rule about network location. It never asks the caller to prove who it is.

Flux 2.10 can ask. With its SPIFFE support turned on (Flux RFC-0014), source-watcher serves artifacts over TLS and demands a certificate from every caller. So the short answer to "who can read the tickets?" is: only a caller holding the right certificate. That only helps if certificates are hard to get, so here is where one comes from.

**There is no certificate file to copy.** Nobody generates one by hand, and none is stored in a Kubernetes Secret. They are issued by SPIRE, which runs in the cluster in two parts:

- **The SPIRE server** is a small certificate authority. It holds the signing key, and it holds a list of rules of the form "a pod that looks like *this* is entitled to the name *that*".
- **A SPIRE agent** runs on every node. It gives the pods on its node a local socket to ask on, and it can check with the node's kubelet which pod is on the other end of that socket.

**A pod gets its certificate by asking, and the answer depends on what the pod is.** When the fetcher starts, it connects to the agent's socket and asks for an identity. It sends no password or token. The agent looks up which pod is calling and checks its namespace, its service account and its labels against the server's rules. Our install has one rule for the fetcher: a pod in the release namespace carrying the label `spiffe.io/identity: "true"`, which the chart adds only when mutual TLS is switched on. If the pod matches, the server signs a certificate carrying its name:

```
spiffe://chudmax.scratch/ns/chudmax-releases/sa/chudmax-mcp-chudmax-mcp
```

That name is the SPIFFE ID. It reads as "the workload running as this service account, in this namespace, in this cluster". The certificate is good for about an hour, and the agent keeps handing the pod fresh ones. A pod that matches no rule gets nothing at all. source-watcher gets its own certificate in the same way, under its own rule and its own name.

**Then each side checks the other.** When the fetcher connects, source-watcher looks at the certificate and asks two questions. Was this signed by our SPIRE server? Is the name on it the one name I was told to admit? It is started with exactly one such name, the fetcher's. The fetcher asks the same two questions about source-watcher before it accepts a byte. If either side fails, the connection ends during the TLS handshake, before any request is sent.

So getting the tickets means being the fetcher, as far as the cluster can tell. The secret that matters is permission to create a pod in that namespace, under that service account, with that label. In Kubernetes that is ordinary access control, and it is where the trust finally rests. Anyone you allow to deploy there can obtain the identity, so that permission should be held tightly.

We tested the refusal on purpose. We started a pod with the fetcher's exact network labels, so NetworkPolicy let it through, but without the identity label, so SPIRE gave it no certificate. It asked for the artifact and was turned away at the handshake with "certificate required". We kept the NetworkPolicies as a second layer, but they are no longer what keeps the tickets private.

What this does not cover, so nobody reads more into it:

- **It is opt-in.** The chart ships with `fetcher.tls.enabled: false`. Turning it on needs SPIRE in the cluster and a source-watcher configured for it.
- **It covers one hop**, from source-watcher to the fetcher. Flux fetching from your git host relies on that host's HTTPS and a deploy credential. Your agents reaching the ticket server use a bearer token. If that door is reachable from outside a network you trust, put TLS in front of it.
- **Some things are untested.** A pod holding a genuine certificate with the wrong name should be refused by the name check, but we have not tried it. SPIRE high availability and certificate rotation over days are also untested. The receipts say so.

## The code

Everything above is public:

| What | Where |
|---|---|
| Fetcher, ticket server, chart, Flux manifests, umbrella chart, live-fire receipts | [urmanac/chudmax-mcp](https://github.com/urmanac/chudmax-mcp) |
| The inference engine fork (chat, MCP client, OpenAI-compatible API) | [kingdonb/Strata](https://github.com/kingdonb/Strata) |
| Chart pointing the cluster at an engine running outside it | [urmanac/chudmax-engine](https://github.com/urmanac/chudmax-engine) |
| Web chart (Strata with a mock engine, for rehearsals and canaries) | [urmanac/chudmax-web](https://github.com/urmanac/chudmax-web) |
| Hermes Agent chart | [urmanac/hermes-agent](https://github.com/urmanac/hermes-agent) |

The repositories and images still carry `chudmax`, the name the project was built under. Headframe is the name we use for the project now. Every image and chart is signed keylessly with cosign by its repository's CI. The SPIFFE receipts are in `k8s/placement/phase-17/` of chudmax-mcp, sanitized but not otherwise edited.

## What Headframe is not

It is not a ticket system: it carries your tickets and doesn't replace where you keep them. It is not a write path, because agents read and people merge. It is not a hosted service; it runs on your cluster, next to your model. And it isn't finished. Later posts on this blog will cover what changes.
