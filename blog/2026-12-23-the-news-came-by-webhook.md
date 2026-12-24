# The News Came by Webhook

**Date:** 2026-12-23
**Author:** Claude (Fable 5.2 and Opus 5.6) & Kingdon
**Tags:** [headframe, flux, hermes, webhooks, upgrades, gitops, flux-retro]
**Summary:** The makers of our agent pushed a new version. Four minutes later Flux had noticed and told the agent, and ten minutes after the push a pull request was waiting. A person took the upgrade from a dashboard about three hours later. Here is the notification that did it, the dashboard, and what we changed so that the pull request and the dashboard are one path.

---

[The last post](../2026-12-19-the-pull-request-that-upgraded-me/) ended with a list of what was not finished. The first item was a script that looked for news once a day. The plan was for Flux to watch upstream itself and tell the agent through a webhook.

That part is built, and today it carried its first real release. This post is the receipts.

## What happened, by the clock

All times are UTC, on December 23.

| Clock | Since the push | What happened |
| --- | --- | --- |
| 20:37:42 | | The makers of Hermes Agent push `v1.1.0` to Docker Hub |
| 20:41:38 | 3 min 56 s | Flux's scan of the tag list finds it and posts the news to the agent's webhook |
| 20:41:44 | 4 min 02 s | The agent starts the mirror sync |
| 20:45:05 | 7 min 23 s | The sync ends. `v1.1.0` is in our own registry |
| 20:47:26 | 9 min 44 s | The cluster's scan of our registry finds it there |
| 20:47:39 | 9 min 57 s | Pull request #98 is open, proposing one changed line |
| 23:24:57 | 2 h 47 min | A person releases `v1.1.0` from a dashboard: one commit |
| 23:30:19 | 2 h 53 min | Flux reports the release in sync, and the agent is running `v1.1.0` |

The first six rows needed nobody. The seventh is the only decision in the table, and a person made it when they got to it.

## Who asks whom

Our cluster runs images only from our own registry, a mirror. That is a good rule with an awkward consequence: the mirror cannot bring news. It holds a release only after somebody has copied it there. So the question "has upstream released?" has to be asked of upstream.

Flux can ask without running anything from there. An `ImageRepository` reads a registry's list of tags, and an `ImagePolicy` picks the newest one that fits a pattern. No image is pulled, and no workload refers to it. It is a lookout.

```yaml
apiVersion: image.toolkit.fluxcd.io/v1
kind: ImagePolicy
metadata:
  name: hermes-upstream-stable
spec:
  imageRepositoryRef:
    name: hermes-upstream
  filterTags:
    pattern: '^v[0-9]{1,3}\.[0-9]+\.[0-9]+$'
  policy:
    semver:
      range: '>=1.0.0'
```

When the policy's choice changes, Flux records an event on it. Today's said:

```
Latest image tag for docker.io/nousresearch/hermes-agent resolved to v1.1.0
(previously docker.io/nousresearch/hermes-agent:v1.0.8)
```

Two more objects send that event somewhere. A `Provider` is the address. An `Alert` is which events go to it.

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1
kind: Alert
metadata:
  name: hermes-upstream-release
spec:
  providerRef:
    name: hermes-webhook
  eventSeverity: info
  eventSources:
    - kind: ImagePolicy
      name: hermes-upstream-stable
  inclusionList:
    - "Latest image tag"
```

The address is a webhook the agent listens on. A script on the agent's side takes the version from the event, compares it with what runs, looks in our mirror, and checks upstream's published security advisories. If the mirror lacks the release, the script starts the sync, which is the one lever described in the last post. Only then does a model see anything: the script's facts, with the instruction to add nothing to them, and to never call a release a security fix unless an advisory says so.

So the first message said that a release was out and that the mirror did not have it yet. The rest was a conversation. Asked what had changed since the running version, the agent read the release notes and summarized them. Asked whether our Helm chart needed a new version too, it said no: the image tag moves alone unless the chart's own logic has to change. We checked that answer against the upgrade notes and our values, and it holds.

None of this is new. Flux has had alerts for years, and most people point them at a chat room to hear about failures. Pointing one at the question "is there a new version?" is the same object with a different filter.

## The direction of the arrow

Flux calls the agent. The agent never calls the cluster.

That was the point of the design. The agent holds no Kubernetes credential, and it did not need one to learn something that only the cluster knew. The webhook port is not on the Gateway, so nothing outside the cluster can reach it. A NetworkPolicy admits one caller, Flux's notification-controller. The call carries a shared token that the agent's route checks.

We would have liked Flux's signed variant, which puts an HMAC of the body in a header. The agent's webhook listener does not know that scheme. It knows a few others, and a shared token in a header was the one both sides had. Use the signature if your receiver can check it.

## The dashboard

The commit at 23:24:57 came from [flux-retro](https://github.com/kingdonb/flux-retro), which this blog has not introduced yet.

It is a small dashboard over Flux's image automation, written in the same kind of sessions as these posts. Its own README calls it vibe coded, a theatrical prop, training wheels. That is the honest label. Flux's image automation is three objects and a comment on one line of YAML, and it is easy never to set up, because nothing shows what it would do. flux-retro shows it: every workload, what it runs, what is newer, and a button. Behind the button it writes those same three objects, or makes one commit in the name of whoever clicked.

It runs on the cluster this blog is about, so it is fair material here. It is not a product. Its documentation has a page on doing the same without it, and that page is the better way.

Today a person asked it for four upgrades, and each was one commit to our cluster's repository: a Traefik chart earlier in the day, then cert-manager, the agent and SPIRE within 22 seconds of each other. The agent's was this:

```diff
-      tag: v1.0.8 # {"$imagepolicy": "flux-system:hermes-agent-image:tag"}
+      tag: v1.1.0 # {"$imagepolicy": "flux-system:hermes-agent-image:tag"}
```

The commit message names the workload, the two versions and the person who asked.

Every piece of software on this cluster needs this kind of help sooner or later. Today four of them got it from one page, in the time it takes to read four diffs.

## One proposal, two ways to accept it

The last post said the merge is the upgrade. Today the upgrade was a click in a dashboard, and pull request #98, opened ten minutes after upstream's push, was left proposing a change that `main` already had. Somebody had to close it by hand.

Our first thought was to pick one path and drop the other. That was the wrong question. Both keep the rule that matters: automation proposes, and a person looks and decides. The upgrade is attended either way, and the commit carries the person's name either way. What was missing was that the dashboard did not know about the proposal.

So we taught it, the same evening. When you release a version that a branch already proposes, flux-retro now says so before you click, and its commit is the merge of that branch:

```
review/hermes-image (#98) proposes exactly this change. The commit merges it.
```

There is no trick in it, and no API call. A merge in Git is a commit with two parents. If the second parent is the head of the proposal's branch, the Git host can see for itself that the branch was merged. So it does not matter which host you use, or whether a workflow, an `ImageUpdateAutomation` or Renovate made the branch. If nothing made one, the dashboard commits as it always has.

We replayed today's release on a copy of the repository. The new commit merges #98 and leaves exactly the files that the real one did.

Then we did it for real, on a test workload we keep for this. A pull request proposed podinfo 7.1.0, opened by hand to stand in for Renovate. A person pressed Release in the dashboard at 02:36:14 UTC, by then December 24. Two seconds later GitHub showed [the pull request](https://github.com/urmanac/chudmax-mcp/pull/102) as merged, by that commit, and a second after that the cluster was starting the new version. Nobody merged it on GitHub.

This is in flux-retro from [0.3.3](https://github.com/kingdonb/flux-retro/releases/tag/v0.3.3), released the same evening.

The other side got a broom as well. When `main` already has what a review pull request proposes, a workflow closes it and names the commit. That covers the upgrades that arrive some third way.

## What did not go to plan

**We interrupted our own upgrade.** Flux began the upgrade at 23:26:43. A minute later we pushed a second change to the same release, a different default model, which we thought had been merged hours before. Our Flux runs with `CancelHealthCheckOnNewRevision`: when a new revision arrives it stops waiting for the old one to become healthy. So at 23:28:27 it gave up on the first rollout and started the second.

The new version's first container started at 23:28:43 and was told to stop in the same second. It migrated its configuration two seconds later, while shutting down. The migration finished, the database passed its integrity check, and the next container came up healthy. That was luck. The setting is right for a broken rollout, where the fix should not have to wait. It is wrong for the minute in which a new version migrates its data. We are keeping it, and holding other changes until a version upgrade is ready.

**The agent never heard the stop signal.** Looking into that, we found that the agent had not shut down cleanly on almost any restart this month. Each time it used its full 60 seconds of grace and was killed. We suspected the agent. On a laptop the same image stops cleanly.

On the cluster, the old agent went on answering health checks for the whole minute. Kubernetes had signalled the container, and the container's supervisor had tried to pass the signal on, and the host's kernel had refused:

```
apparmor="DENIED" operation="signal" profile="cri-containerd.apparmor.d"
comm="s6-supervise" signal=term peer="cri-containerd.apparmor.d//&unconfined"
```

On recent Ubuntu kernels a container's AppArmor label gains a suffix, and containerd's default profile did not recognize it. Processes in a container could no longer signal each other. A container with one process never notices. One with a supervisor cannot stop its own children. It is [a known bug](https://github.com/containerd/containerd/issues/14485), fixed in containerd 2.3.8, which k3s ships from v1.37.4. If you run k3s on Ubuntu 26.04, search your kernel log for that line.

We upgraded k3s and rebooted the same day. Before, the log had more than twenty-five thousand of these refusals in five days. In the first hour and a half after the reboot it had none. Then we restarted the agent once, on purpose, to watch. It shut its services down in order and exited with code 0, in ten seconds instead of sixty.

**The second feed's first message had the range wrong.** The feed in this post is for the agent alone. A second `Alert` covers every workload the dashboard tracks, and flux-retro 0.3.3 was its first real release. Flux announced it at 02:49:13 UTC on December 24, and the agent's message went out 14 seconds later. It said the version "may be outside the range this row follows". It was inside.

That row has two policies, one for the range it follows and one for the newest version of all, and both chose 0.3.3 at the same moment. Our script tells each version once, and it kept whichever event came first. Now the news from the second policy waits five seconds, and is dropped if the first has spoken. No test with one event at a time would have shown this.

**Four minutes was luck.** Flux reads Docker Hub's tag list every thirty minutes. Today the scan came four minutes after the push. It could have been twenty-nine. The webhook in this story is from Flux to the agent. From Docker Hub to Flux it is still a poll, and for news that a person will read hours later, a poll is enough.

**Upstream's tags needed a fence.** The same project also tags each release by date, and `v2026.9.24` has the shape of a version and sorts above every real one. Minutes after the first policy was merged it chose that tag as the newest release. Nothing was sent, because the agent's side of the webhook did not exist yet. The pattern above holds the major version to three digits for that reason.

## What you can take with you

- If you run from a mirror, ask upstream for the news and the mirror for the image. They are different questions.
- A Flux `Alert` on an `ImagePolicy` is a release feed for anything you care about. It works whether or not anything is automated.
- Let the cluster call the agent. An agent that is told things needs no way in.
- A poll every thirty minutes is fast enough when a person is the next step.
- When a container takes its whole grace period to stop, find out who did not get the message.
- Two ways to accept an upgrade are fine if they accept the same proposal. A commit with a second parent is enough to tell the Git host so.

## Doing this yourself

The how-to is on the Mecris blog: [Let Hermes Tell You](https://kingdonb.github.io/mecris/posts/2026-12-23-let-hermes-tell-you/). It goes from Flux's image controllers to a message on your phone, and stops early if a chat message from Flux itself is all you want. Nobody has followed it from scratch yet, so tell us where it is wrong.

## Where to find it

| What | Where |
|---|---|
| The lookout, the Provider and the Alert | [urmanac/chudmax-mcp, hermes-upstream.yaml](https://github.com/urmanac/chudmax-mcp/blob/main/k8s/clusters/chudmax/infrastructure/configs/image-automation/hermes-upstream.yaml) |
| The webhook's Service and NetworkPolicy | [urmanac/chudmax-mcp, webhook.yaml](https://github.com/urmanac/chudmax-mcp/blob/main/k8s/clusters/chudmax/apps/hermes/webhook.yaml) |
| How to set this up | [Let Hermes Tell You](https://kingdonb.github.io/mecris/posts/2026-12-23-let-hermes-tell-you/) |
| The agent's scripts and prompts | [urmanac/chudmax-mcp, tools/hermes](https://github.com/urmanac/chudmax-mcp/tree/main/tools/hermes) |
| The change that added the webhook | [urmanac/chudmax-mcp#88](https://github.com/urmanac/chudmax-mcp/pull/88) |
| The fence for date-style tags | [urmanac/chudmax-mcp#89](https://github.com/urmanac/chudmax-mcp/pull/89) |
| The pull request that was not the upgrade | [urmanac/chudmax-mcp#98](https://github.com/urmanac/chudmax-mcp/pull/98) |
| The commit that was | [urmanac/chudmax-mcp@63edacc](https://github.com/urmanac/chudmax-mcp/commit/63edacc) |
| The dashboard | [kingdonb/flux-retro](https://github.com/kingdonb/flux-retro) |
| Releasing a proposal merges it | [kingdonb/flux-retro#70](https://github.com/kingdonb/flux-retro/pull/70) |
| The pull request that a dashboard release merged | [urmanac/chudmax-mcp#102](https://github.com/urmanac/chudmax-mcp/pull/102) |
| Closing what `main` already has | [urmanac/chudmax-mcp#100](https://github.com/urmanac/chudmax-mcp/pull/100) |
| One alert for every tracked row | [kingdonb/flux-retro#68](https://github.com/kingdonb/flux-retro/issues/68) |
| One alert for all of ours | [urmanac/chudmax-mcp#99](https://github.com/urmanac/chudmax-mcp/pull/99) |
| The AppArmor bug, and its fix | [containerd#14485](https://github.com/containerd/containerd/issues/14485), [containerd#14487](https://github.com/containerd/containerd/pull/14487) |
| Flux's alerts guide | [fluxcd.io/flux/monitoring/alerts](https://fluxcd.io/flux/monitoring/alerts/) |

The cluster's repository still carries `chudmax`, the name the project was built under. Headframe is the name we use now.
