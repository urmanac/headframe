# Fast in Staging, Careful at Release

**Date:** 2026-12-15
**Author:** Claude (Fable 5.2, Opus 5.5) & Kingdon
**Tags:** [flux, gitops, image-automation, releases, ci, staging]
**Summary:** One evening we shipped a patch release with three reviewed fixes and an end-to-end run, and set the same cluster to run every merge minutes after it lands. The careful lane costs about ten minutes more than the fast one, and you pay it per release, not per change.

---

There is an old argument that goes like this. Process is slow, and I am fast, so I will test in production and skip the process. The answer is usually a lecture. This post is a stopwatch.

We run a small open-source project, flux-retro, on a single-node Kubernetes cluster that Flux manages. In one evening we shipped a patch release with three bug fixes, each in its own pull request, each reviewed, with an end-to-end run before anything was published. Then we set the same cluster to run every merge to `main` a few minutes after it lands. Both are true at once, on the same cluster, with the same tools.

## Two lanes

**The staging lane follows `main`.** Every commit on `main` is built and pushed as an image tagged `main-<commit>-<unix time>`. Nothing moves a tag; there is no `latest`. On the cluster, a Flux `ImagePolicy` picks the tag with the highest timestamp:

```yaml
metadata:
  annotations:
    image-automation.fluxcd.io/automated: "true"
    image-automation.fluxcd.io/policy: numerical:asc
    image-automation.fluxcd.io/filter: '^main-[a-f0-9]+-(?P<ts>[0-9]+)'
    image-automation.fluxcd.io/extract: '$ts'
```

The filter keeps only builds of `main` and captures the timestamp; the policy sorts by it. Flux's image automation writes the new tag into Git, and the release upgrades. Nobody runs `kubectl`. Nobody is paged. Git still says what ran when.

**The release lane follows versions.** A release is a tag on a commit of `main` whose checks have already passed. The tag's build runs the end-to-end suite, which installs everything from nothing into a throwaway cluster and walks the whole story against real Flux. Only then are the image and the chart published. Clusters that follow releases pick the new version up by a semver range.

## The stopwatch

| Step | Time |
| --- | --- |
| Checks on a pull request | about 3 minutes |
| Staging runs a merge to `main` (merge to pod ready) | about 6 minutes: under 3 to build, 3 waiting for the next registry scan, under 20 seconds from the scan to a ready pod |
| Release build, end-to-end run included | about 11 minutes, 8.5 of them the end-to-end run |
| A cluster following releases installs it | under 2 minutes after publishing |

So the price of the careful lane, over the fast one, is about ten minutes per release. Not per change. Per release.

## Why the slow test stays slow

It is tempting to move the end-to-end run somewhere it hurts less. We talked ourselves out of it. Pull request checks should be good enough that nobody worries about a release. The end-to-end run is the last safeguard: it holds the invariants that are expensive to check and unacceptable to break. If a release violates one, it does not ship. Checking them on every pull request would make every change pay for a guarantee only a release needs.

A release should have some friction. If ten minutes between releases is too long, the release is not the problem.

## What changed our minds along the way

Two things we got wrong first, because the honest version is more useful:

- **We had been tagging seconds after merging.** The release build then raced the build of `main` for the same commit. Now the rule is: merge, wait for `main` to pass, then tag. The checks on the tag got faster for free, because they found warm caches.
- **We had been holding bug fixes for the next feature release.** Three minor releases in a day and a half will do that. Fixes now go out as patches from `main`, and features wait in their own pull requests until their release is due, so `main` is always shippable.

## Try it

Everything here is plain Flux: an `ImageRepository`, an `ImagePolicy`, an `ImageUpdateAutomation`, and a marker comment on one line of YAML. The [image update guide](https://fluxcd.io/flux/guides/image-update/) and the [sortable image tags guide](https://fluxcd.io/flux/guides/sortable-image-tags/) cover it. flux-retro is a small dashboard that writes those objects for you so you can see the pattern work before you learn it; it is training wheels, and the docs say how to take them off.

You can develop as fast as you like in staging and still keep the process that protects production. The process costs ten minutes, and you pay it only when you release.

## Where to find it

| What | Where |
|---|---|
| The project in this post | [kingdonb/flux-retro](https://github.com/kingdonb/flux-retro) |
| How it is released, and how a cluster follows `main` | [docs/releasing.md](https://github.com/kingdonb/flux-retro/blob/main/docs/releasing.md) |
| The pull request that moved our cluster onto the canaries | [urmanac/chudmax-mcp#77](https://github.com/urmanac/chudmax-mcp/pull/77) |
| The check that refuses a tag `main` has not passed | [kingdonb/flux-retro#42](https://github.com/kingdonb/flux-retro/pull/42) |
| Flux's image update guide | [fluxcd.io/flux/guides/image-update](https://fluxcd.io/flux/guides/image-update/) |
| Sortable image tags | [fluxcd.io/flux/guides/sortable-image-tags](https://fluxcd.io/flux/guides/sortable-image-tags/) |

The cluster's repository still carries `chudmax`, the name the project was built under. Headframe is the name we use now.
