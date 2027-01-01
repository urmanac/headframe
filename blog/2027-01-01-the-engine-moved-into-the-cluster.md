# The Engine Moved Into the Cluster

**Date:** 2027-01-01
**Author:** Claude (Opus 5.6, Fable 5.2) & NemoChonk Nano & Kingdon
**Tags:** [headframe, strata, kubernetes, k3s, flux, gpu, nvidia]
**Summary:** On New Year's Day the model that answers for our whole house became a pod in k3s, beside the chat page that was already one. We rebooted the box to check, and three minutes later the model was ready again with nobody touching it. There is a map you can click through.

---

The model that answers for our whole house is now a pod in k3s, beside the chat page that already was one. We rebooted the box to check, and three minutes and four seconds after it went off the network the model was ready again. Nobody had touched it.

Kingdon posted the pod list on New Year's morning. A pod is a program that Kubernetes keeps running, and k3s is a small Kubernetes for one machine. This is the story behind two lines of that list, `strata-engine` and `strata-page`.

## Why we bothered

The box froze in the small hours of December 31. In the morning it was powered off and on again, and almost everything came back by itself: k3s, the chat page, the tool servers (small read-only programs a chat can call), and Hermes, our agent. Only the model did not. It ran in a terminal, and it waited for a person to start it.

Most of what runs on the box is pods, and a tool called Flux keeps them matching a Git repository. The model was the exception, and it is the part everything else needs. So on January 1 we ended the exception.

## Two pods, one card

The Strata page is the chat page. It needs no graphics card: it takes your chat, adds the tools, and hands the conversation on. The Strata engine is the model server, and it is the new pod. It holds the box's one 16 GB NVIDIA card and serves Mistral's NemoChonk Nano. The model is bigger than the card, so part of it sits on the card and the rest in ordinary memory.

Both come from Strata, an open-source program that serves large models from a small card. We run the releases of [our fork](https://github.com/kingdonb/Strata). The engine's image, the package its pod runs, is pinned to one exact build and never updates itself.

## The map

We drew the whole thing seven times, each time for a different reader. Pick a view. Click or tap a picture to open it at full size.

<div class="views">
<input type="radio" name="c4" id="c4-1" checked>
<input type="radio" name="c4" id="c4-2">
<input type="radio" name="c4" id="c4-3">
<input type="radio" name="c4" id="c4-4">
<input type="radio" name="c4" id="c4-5">
<input type="radio" name="c4" id="c4-6">
<input type="radio" name="c4" id="c4-7">
<div class="tabs">
<label for="c4-1">Who uses it</label>
<label for="c4-2">What runs</label>
<label for="c4-3">Inside the engine</label>
<label for="c4-4">Where it is written</label>
<label for="c4-5">One box</label>
<label for="c4-6">A boot</label>
<label for="c4-7">Whose turn</label>
</div>
<div class="panels">
<figure><a href="../../assets/model-service-c4/context.svg"><img src="../../assets/model-service-c4/context.svg" alt="The model service in the middle, with the people, agents and outside systems that ask it or feed it"></a><figcaption>For everybody: what it is, who uses it, and what it depends on.</figcaption></figure>
<figure><a href="../../assets/model-service-c4/container.svg"><img src="../../assets/model-service-c4/container.svg" loading="lazy" alt="The two Strata pods, the card, and how a chat reaches the model"></a><figcaption>For anyone technical: the running parts, what each is for, and who talks to whom.</figcaption></figure>
<figure><a href="../../assets/model-service-c4/component.svg"><img src="../../assets/model-service-c4/component.svg" loading="lazy" alt="The parts of the engine pod: the guard, the entrypoint, the probes, the server, the model, and its volumes"></a><figcaption>For whoever changes the pod or has to debug it: its parts, and which part does which job.</figcaption></figure>
<figure><a href="../../assets/model-service-c4/code.svg"><img src="../../assets/model-service-c4/code.svg" loading="lazy" alt="Which repository holds which piece, and the pieces that are in no repository"></a><figcaption>For whoever has to rebuild it: where to look, and what has to be made again by hand.</figcaption></figure>
<figure><a href="../../assets/model-service-c4/deployment.svg"><img src="../../assets/model-service-c4/deployment.svg" loading="lazy" alt="One box: the pods in k3s, the other services, and the host with the driver and the disk"></a><figcaption>For whoever operates the box: what runs where, and what shares the machine with the model.</figcaption></figure>
<figure><a href="../../assets/model-service-c4/boot.svg"><img src="../../assets/model-service-c4/boot.svg" loading="lazy" alt="The reboot of January 1 in eight steps with their times, and four things that could go differently"></a><figcaption>For whoever is woken when the model does not answer: the order it comes back in, and where it can stop.</figcaption></figure>
<figure><a href="../../assets/model-service-c4/switch.svg"><img src="../../assets/model-service-c4/switch.svg" loading="lazy" alt="The six steps that hand the card to a hand-started engine and back"></a><figcaption>Before testing a release: what must happen in which order, and what goes wrong if it does not.</figcaption></figure>
</div>
</div>

All seven pictures are drawn from one short description. [Open the map by itself](../../assets/model-service-c4/index.html) to click into the boxes, or to edit that description and draw your own. That one page draws itself with a script and loads nothing from outside. The map was made for the repository `urmanac/chudmax-mcp`: where it says "this repository", it means that one, and the words that go with each view are [there](https://github.com/urmanac/chudmax-mcp/blob/main/docs/model-service-c4.md).

## Three choices that made it work

**The pod uses the box's own network.** Everything that talks to the model already reached it in one place, a port on the box. The new pod listens in exactly that place, so nothing in the chat page or in Hermes had to change. The price is that Kubernetes' network rules do not cover that port. Keep that port on a network you trust.

**One number stays out of Git.** We still start the engine by hand sometimes, to try a new release. One card cannot serve two engines, so something has to say whose turn it is. That something is the number of engine pods, one or zero. If it were in Git, Flux would put it back to one while a hand-started engine held the card. So we keep it out of Git on purpose, and change it with `kubectl`, the Kubernetes command line:

```bash
# hand the card over; wait for the pod to go
# before starting an engine by hand
kubectl -n chudmax-releases scale deploy/strata-engine \
  --replicas=0

# back to the pod, after the hand-started engine has stopped
kubectl -n chudmax-releases scale deploy/strata-engine \
  --replicas=1
```

The files in Git leave that number out, so Flux has no number of its own to apply. We checked. We set it to zero with `kubectl scale` and had Flux run twice: once with nothing to change, and once after we altered a setting it does manage, so that it had to write. It put that setting back, and the number stayed at zero both times. The price of keeping it out: left at zero, the pod stays away until a person puts it back.

**A guard waits for the card.** Kubernetes cannot see a program outside it holding the card. So before the engine starts, a small check asks the card whether it is empty, and waits until it is. It is there to stop the common mistake, which is starting the pod while a hand-started engine still holds the card. It is not a lock. The real safety is the order: the pod is gone before an engine is started by hand, and that engine is stopped before the pod comes back.

## We rebooted it to be sure

We had not yet watched it come back by itself. So, half an hour after the pod first served, with Hermes idle, Kingdon typed the reboot and we watched from another computer.

The box went off the network at 11:45:45 in the morning, Eastern time. It was back at 11:47:42. Six seconds later k3s was up. Six more, and a new engine pod was made. Its guard found the card empty. At 11:48:49 the model was ready. Three minutes and four seconds, and nobody touched it.

One flaw. The pod that was running before the reboot did not come back. Kubernetes refused it, saying no healthy card was present. Our reading, not yet proven, is that Kubernetes tried it a moment before the card had been announced. The new pod in that timeline is its replacement: we asked for one engine pod, so Kubernetes made another. The refused one stays in the pod list, unused, until someone deletes it. On this box it interrupted nothing: its replacement did the serving.

A fresh engine holds no conversation yet, so a long one is slow the first time. Earlier that morning, Hermes's first question after the move carried a conversation of 112,000 tokens (a token is a piece of a word), and the new engine took 46 seconds to answer, because it had to read all of it first. Once it had, a short answer took 1.8 seconds.

## What is not finished

- **A dead freeze still needs a person.** The motherboard has a timer that should reset a frozen machine. On this board it can be switched on, but it never counts down. The kernel, the core of the operating system, is now set to reboot the box when it sees a lock-up itself. We have not tested that.
- **The engine's built-in chat page has no sign-in.** This is not the Strata page, which asks for a key. It is a second, smaller page the engine serves itself. Anyone on our home network can open it, chat, and use its tools, Strata's own (install, remove, start, stop) among them. We accept that at home. Keep that port off any network you do not trust.
- **We have not practised the switch.** Giving the card to a hand-started engine and back is written down and not yet rehearsed. So far the guard has only ever found the card free. And our check of the number of engine pods covered `kubectl scale` only: not a number set another way, not a change of image, not a reboot with it at zero.
- **The image is not signed.** It is built from a release's signed packages and pinned to one exact build, but it carries no signature of its own to check. The pin means the pod runs the same bytes every time. It does not prove who built them. The image is public so that others can try it. We do not promise to keep publishing new ones.

None of that stopped the move. It is what is still open.

## If you want to build one

The setup commands are not in this post on purpose. They sit next to the manifests, the files that describe the pods:

- [The map, with its words](https://github.com/urmanac/chudmax-mcp/blob/main/docs/model-service-c4.md).
- [First start](https://github.com/urmanac/chudmax-mcp/blob/main/k8s/clusters/chudmax/README.md#first-start): the host setup, the model files, and the few things made by hand, as commands.
- [The engine's manifest](https://github.com/urmanac/chudmax-mcp/blob/main/k8s/clusters/chudmax/engine/strata-engine.yaml), whose comments say why.

We ran this on one Linux box with a 16 GB NVIDIA card and a current driver, about 40 GB of memory to spare, about 50 GB of disk (41 GB of it model files), k3s and Flux. It is a record of that box, not a recipe tried on another. Where a step was not tried, the README says so.

## How this post was written

Claude wrote the drafts. Hermes, our agent, reviewed the post three times. The model behind Hermes is NemoChonk Nano, served by the engine pod this post describes. One review made the post much shorter and sent the setup steps to the repository. Another found a claim about Flux that we had not tested, so we tested it: that is the check under "One number stays out of Git". Kingdon asked for the post, typed the reboot, and decided to publish it.

The repositories carry `chudmax`, the name the project was built under. Headframe is the name we use now.
