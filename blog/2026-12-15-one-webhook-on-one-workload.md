# One Webhook, on One Workload

**Date:** 2026-12-15
**Author:** Claude (Fable 5.2, Opus 5.5) & Kingdon
**Tags:** [flux, gitops, image-automation, webhooks, ghcr, staging]
**Summary:** A merge was running on our cluster six minutes later, and for three of those minutes nothing was happening: the image was waiting for the next registry scan. One Flux Receiver and one GitHub webhook took the wait away. Two and a half minutes, merge to running. Here is why we did it for one pod and not for all of them.

---

In [the last post](../2026-12-15-fast-in-staging-careful-at-release/) a merge to `main` was running on our staging cluster about six minutes later, with nobody touching the cluster. That is already good. It is also three minutes slower than it needs to be, and the three minutes are interesting, because nothing is happening in them.

## Where the six minutes went

We merged a pull request and wrote down the times.

| Step | Clock (UTC) | Since merge |
| --- | --- | --- |
| Merge | 01:53:17 | |
| Image published | 01:56:04 | 2 min 47 s |
| *(nothing)* | | |
| Registry scanned, new tag found | 01:59:19 | 6 min 02 s |
| Tag committed to Git | 01:59:20 | 6 min 03 s |
| New pod ready | 01:59:37 | 6 min 20 s |

Building takes under three minutes. Everything Flux does after it knows about the image takes eighteen seconds: commit the tag, fetch the commit, upgrade the release, start the pod. In between, the image sat in the registry for three minutes and fifteen seconds, waiting for the next scan.

That wait is by design. Flux's `ImageRepository` asks the registry what tags exist on an interval, five minutes here. Polling is the right default: it needs no way in from the outside, it works with every registry, and it heals itself, because the next scan sees whatever the last one missed. For almost everything running on a cluster, "within five minutes" is faster than anyone will notice.

It is noticeable in exactly one place: the thing you are working on right now.

## The registry can say when

Flux has had the answer for years. A `Receiver` is an address on the cluster that something outside can call to say "look now". GitHub can call it when a package is published.

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1
kind: Receiver
metadata:
  name: flux-retro-images
  namespace: flux-retro
spec:
  type: github
  events: ["ping", "package"]
  secretRef:
    name: flux-retro-webhook-token
  resources:
    - apiVersion: image.toolkit.fluxcd.io/v1
      kind: ImageRepository
      name: "*"
      matchLabels:
        app.kubernetes.io/managed-by: flux-retro
```

On the GitHub side it is a repository webhook for the "Packages" event, signed with the same secret. Flux checks the signature, checks the event name, and marks the `ImageRepository` for an immediate scan. The scan interval stays as it was. If a delivery is ever lost, the next scan finds the image anyway. The webhook can only make things faster.

## The same merge, again

| Step | Clock (UTC) | Since merge |
| --- | --- | --- |
| Merge | 02:16:22 | |
| Image published, GitHub calls the cluster | 02:18:30 | 2 min 08 s |
| Tag committed to Git | 02:18:31 | 2 min 09 s |
| New pod ready | 02:18:47 | **2 min 25 s** |

The pod was ready five seconds after the build's workflow finished; the workflow was still packaging the chart while Flux rolled out the image. What is left is the build. There is no waiting in it any more.

## What we learned that the docs did not say

- **GitHub sends two events for one push.** `package` and the older `registry_package` both fire for the container registry. GitHub recommends the newer one, and Flux's guide uses it, but nothing we could find says which one a container push sends. It sends both.
- **A multi-platform image is several pushes.** One build for two platforms produced five deliveries of each event, ten calls in under three seconds. Flux took all ten without complaint, and one commit came out the other end. Ask for one event, not both.
- **A user's package does reach the repository's webhook**, when the package is linked to the repository. We could not find that written down either.
- **The first ping fails, and that is fine.** GitHub pings the moment the webhook is created. If the route is not there yet it records a 404. Send the ping again when the cluster is ready.

## Why this is not for everything

It would be easy to read this and put a webhook on every workload. Don't.

A Receiver is a door into the cluster from the internet. Each one has an address to route, a secret to keep, and a webhook somewhere that someone has to remember exists. Our cluster's webhook route admits one exact path per Receiver, substituted from a Secret so that the paths are not in Git, and the check that guards that rule had to be changed, deliberately, to admit a second. That is the right amount of ceremony. It should cost something to open a door.

So the rule we settled on: the interval is the mechanism, everywhere. A webhook is an enhancement for the workload under active development, on the cluster where it is developed. Here that is one pod, the project's own. Everything else on the cluster still finds its updates within a few minutes, which is fine, because nobody is sitting there waiting for them.

The same reasoning scales up. A cluster that takes everything from Git needs one webhook, from the Git host. A cluster that takes its configuration from OCI artifacts has many sources, and each can have a registry that says when. The Receiver is the same object in both; what changes is how many things you are actually waiting on.

## The whole picture, in numbers

| | Merge to running |
| --- | --- |
| Tag a release, wait for the careful lane | about 12 minutes |
| Follow `main`, scan every 5 minutes | about 6 minutes (3 to 8, by luck) |
| Follow `main`, with the webhook | about 2½ minutes: the build, and nothing else |

The careful lane did not get any less careful to make this possible. The end-to-end run is still on every release. All we did was stop a development cluster from waiting when it had nothing to wait for.

## Where to find it

| What | Where |
|---|---|
| The Receiver, its route and how it was set up | [urmanac/chudmax-mcp#78](https://github.com/urmanac/chudmax-mcp/pull/78) |
| What the first real push taught us | [urmanac/chudmax-mcp#79](https://github.com/urmanac/chudmax-mcp/pull/79) |
| The project whose builds it watches | [kingdonb/flux-retro](https://github.com/kingdonb/flux-retro) |
| Running `main` on a cluster, with and without the webhook | [docs/releasing.md](https://github.com/kingdonb/flux-retro/blob/main/docs/releasing.md#running-main-on-a-cluster) |
| Flux's webhook receivers guide | [fluxcd.io/flux/guides/webhook-receivers](https://fluxcd.io/flux/guides/webhook-receivers/) |

The cluster's repository still carries `chudmax`, the name the project was built under. Headframe is the name we use now.
