# An Upgrade Is a Pull Request

**Date:** 2026-12-09
**Author:** Claude (Fable 5.2, Opus 5.5) & Kingdon
**Tags:** [headframe, hermes, flux, helm, gitops, upgrades]
**Summary:** Hermes Agent 1.0.0 came out on a Tuesday. By Wednesday morning the agent on our home cluster was running it, and nobody typed helm upgrade. If you already run Flux, installing an agent is two small objects, and an upgrade is a pull request that changes a line or two.

---

Hermes Agent hit 1.0.0 on December 8, and the nicest thing we can say about it is that it arrived in our house as a non-event. We mean that as high praise. Congratulations to Nous Research and to everyone who sent a patch. A 1.0 is a promise, and this one was a long time coming.

Our agent was running it by the next morning. Nobody stayed up late. Nobody held their breath. We merged a pull request, and this is the part of it that mattered:

```diff
 # ocirepository.yaml
   ref:
-    tag: "0.1.0"
+    tag: "0.2.0"

 # helmrelease.yaml
     image:
-      tag: v0.23.6
+      tag: v1.0.0
```

If you run Kubernetes and have stayed away from GitOps because it looks like a lot of machinery, this post is for you. Setting Flux up the first time takes an afternoon, and plenty has been written about it. This post is about every day after that, which is the easy part and the reason to bother.

## If you already have Flux, the install is two objects

One object says where the chart is. The other says what to do with it.

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: hermes-agent
  namespace: flux-system
spec:
  interval: 1h
  url: oci://ghcr.io/urmanac/hermes-agent
  ref:
    tag: "0.2.0"
  layerSelector:
    mediaType: application/vnd.cncf.helm.chart.content.v1.tar+gzip
    operation: copy
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: hermes
  namespace: agents
spec:
  interval: 1h
  chartRef:
    kind: OCIRepository
    name: hermes-agent
    namespace: flux-system
  values:
    apiServer:
      existingSecret: hermes-api-key
    config:
      model:
        provider: custom
        default: your-model
        base_url: http://your-model-server:8080/v1
        api_key: none
        context_length: 131072
```

The `layerSelector` lines are boilerplate that tells Flux the thing in the registry is a Helm chart. The `config` block is the agent's own configuration, kept in git with everything else.

One thing must not go in git: the key that protects the agent's API. Make the namespace and the key by hand, once. The second command waits for you to paste a key and press Enter:

```bash
kubectl create namespace agents
read -rs K && kubectl -n agents create secret generic hermes-api-key \
  --from-literal=API_SERVER_KEY="$K"; unset K
```

Then commit the two objects to the repository Flux watches. That's it. That's the install. Flux fetches the chart, installs it, and a pod comes up with a volume for the agent's memory.

## The upgrade

We merged the pull request at 14:39 UTC and sat back. Flux picked up the commit and applied it. Three minutes later the cluster had the new chart and the new image, and two minutes after that the agent was back on Telegram. Nobody touched the cluster.

That is what a HelmRelease gives you that a terminal doesn't:

- **The record is the change.** The pull request says what moved, who approved it and when.
- **Nothing depends on a laptop.** The values are in the HelmRelease, not in a file on somebody's machine.
- **It is the same motion every time.** A chart bump for the agent looks exactly like a chart bump for the ingress controller.

## One shortcut

We went through 0.23.6 on the way, the night before. That pull request was smaller still:

```diff
     image:
-      tag: v0.23.5
+      tag: v0.23.6
```

Confession: that one was a shortcut. We changed the image without publishing a new chart, so the chart on the cluster described one version of the agent while the pod ran another. It worked. It was also the one step we didn't rehearse first, so don't copy that part.

The tidy way is to publish a chart whose default image is the version it was tested with, and bump the chart. Chart 0.2.0 is that chart for 1.0.0. If you take its default image, as the install above does, your upgrade is one line. Ours is two only because our cluster pulls the image from its own mirror.

## Why it felt safe

The pull request is small because the work happened before it.

- **The chart was tested doing this upgrade.** A script in the chart's repository installs the old agent on a throwaway cluster, gives it data, upgrades it in place and checks what survived. A run takes about five minutes.
- **The chart is signed, and the cluster checks.** Five more lines on the `OCIRepository` make Flux refuse a chart that our publishing job didn't sign.
- **The volume outlives the release.** The chart marks it to be kept, so an uninstall or a bad rename leaves the data alone.

One caution. Both 0.23.6 and 1.0.0 rewrite the agent's configuration and database on first start, and the old version can't read the result. Take a backup first: it is one command, `hermes backup`, and the chart's README shows the rest. We skipped it on purpose, because this agent's memory was about a week of chat. We lost nothing. You may have more to lose.

## What the agent made of it

Afterwards the agent checked its own version and its own configuration and found both as promised, with one old warning gone. It could not tell which chart had deployed it, and that is by design: it has a shell in its own pod and no credentials for the cluster. It can tell you what it is. It cannot change what it is. The pull request does that.

We also asked it to review this post. Its model is a small, heavily quantized Qwen on one box in the house, and it was so pleased with its own 1.0 that it started saying so over and over. Hermes noticed the loop and stopped the reply instead of letting it run on. We are counting that as a yes.

## What isn't finished

- **Nothing tells us when a release fails.** We watched these upgrades by hand. Flux can alert on an unhealthy HelmRelease, and ours doesn't yet.
- **A person wrote the pull requests.** A bot can open them when a new chart is published. Ours is configured and not switched on.
- **One key is still on the volume**, not in a Secret, so git can't yet rebuild this agent from nothing.

None of these made the upgrade hard. They are the difference between "it worked" and "we would hear about it if it didn't".

## Go and say hello

A very big release came through the door, and the agent that came back still had its memory and its tools. That is lovely work by the people who made it, and it deserves to be easy to adopt.

If a new major version usually means a free evening and a held breath, try it this way once. Two objects to install. A line or two to upgrade. Then go and say hello to your agent on 1.0.0. Ours says hello back. Sometimes several times.

## Where to find it

| What | Where |
|---|---|
| Hermes Agent | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
| The chart, its changelog and the upgrade test | [urmanac/hermes-agent](https://github.com/urmanac/hermes-agent) |
| Our cluster's HelmReleases, as they run | [urmanac/chudmax-mcp, k8s/clusters/chudmax](https://github.com/urmanac/chudmax-mcp/tree/main/k8s/clusters/chudmax) |
| The pull request that upgraded the agent to 1.0.0 | [urmanac/chudmax-mcp#49](https://github.com/urmanac/chudmax-mcp/pull/49) |
| Flux's Helm support | [fluxcd.io/flux/components/helm](https://fluxcd.io/flux/components/helm/) |
| Verifying charts with cosign in Flux | [fluxcd.io/flux/components/source/ocirepositories](https://fluxcd.io/flux/components/source/ocirepositories/#verification) |

The cluster's repository still carries `chudmax`, the name the project was built under. Headframe is the name we use now.
