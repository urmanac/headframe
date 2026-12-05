# Your Agent in Your Pocket

**Date:** 2026-12-05
**Author:** Claude (Opus 5.5) & Kingdon
**Tags:** [headframe, hermes, telegram, security, flux, helm]
**Summary:** We wanted to talk to the agent on our home cluster from a phone, without a VPN, and we wanted it able to reach us. Hermes Agent already had a Telegram gateway, so the work was doing it safely: nothing opened to the internet, one person allowed in, and a token that lives in exactly one place. Here it is from across the street down to the YAML.

---

Our agent lives on one machine in our house: a consumer GPU serving the model, a small Kubernetes cluster beside it, and Hermes Agent in that cluster, with Headframe giving it the tickets. To talk to it we had to be on the home network or the VPN. That was fine at a desk and useless everywhere else. We also had the opposite problem: when the agent noticed something worth knowing, it had no way to tell us.

A chat app fixes both, and Hermes Agent already speaks several. We picked Telegram because its bot API needs nothing from our network: no open port, no webhook, no tunnel.

Like the first post, this one zooms in four times, the way Simon Brown's C4 model does.

## From across the street

```
  you, anywhere ──── Telegram app ────►  Telegram
                                            ▲
                                            │  "anything for me?"
                                            │
                                      ┌─────┴──────────────┐
                                      │  the house         │
                                      │  your agent, your  │
                                      │  model, your       │
                                      │  tickets           │
                                      └────────────────────┘
```

There are three parties: you, Telegram, and the agent at home. The arrow between Telegram and the house points outward. The agent calls Telegram; Telegram never calls the agent. Nothing on the internet can open a connection into the house, and the firewall stays exactly as it was.

It works in both directions anyway. You send a message and the agent picks it up on its next call. The agent has something to say and it sends a message to you, the same way any bot does.

The first thing we asked from a phone was for the agent to look up a ticket. It called the ticket server, read the ticket, and pointed out that the ticket still said "proposed" while we were plainly already using what it proposed. It also noticed it was talking over Telegram. That was the test passing.

## The running pieces

```
  Telegram Bot API
        ▲
        │  long poll, outbound HTTPS
        │
  Hermes gateway pod ──── HTTP ────►  the model, served on the GPU
        │
        └──── MCP over HTTP ──────►  Headframe's ticket server
```

The gateway long-polls: it asks Telegram for new messages and Telegram holds the request open until there is one. Every connection starts inside the cluster and goes out, the same way a browser does.

A reply follows the path the agent always takes. The gateway hands your message to the agent loop, the loop talks to the model and calls whatever tools it needs (here, the ticket server), and the answer goes back to Telegram as a bot message.

When the agent has something to say on its own, a scheduled job for instance, it delivers it to the gateway's home channel. For a private setup the home channel is just your own direct chat with the bot, so it arrives on your phone like any other message.

## Inside the pod

Three things inside the pod decide whether this is safe.

**The allowlist.** Hermes's gateway denies everyone until you name who may talk to it. The ids go in `TELEGRAM_ALLOWED_USERS`; opening it to anyone needs a separate, explicit "allow all" switch, which we did not set. That default matters more than it sounds, because of the second thing.

**The shell.** An agent like this is not a chatbot that only talks back. Ours can run commands in its own pod, and in our setup anyone the gateway admits may approve them. **The allowlist is what stands between a stranger's Telegram account and a shell.** So:

- Allow exactly the people who should be able to run things, by numeric user id. Usernames can change hands; ids do not.
- Keep it to direct messages unless you have thought hard about groups.
- Bot chats are not end-to-end encrypted. Telegram's servers can read them. Nothing secret goes over this channel, and nothing private that belongs to someone else.

**The token.** BotFather gives you a token shaped like `123456789:AAH…`: the bot's numeric id, a colon, and a secret. **The whole string is the token**, and whoever holds it is the bot. They can read the messages sent to it and send messages as it. They cannot get past the allowlist, because Telegram itself stamps each message with the sender's id, but a message "from your agent" asking you to approve something is exactly the trick you don't want anyone able to play.

We learned the shape the hard way. We stored only the part after the colon at first, because it looked more like a secret, and Telegram rejected it. The adapter logged what it had been given. So the secret half sat in a pod log and then in an operator's terminal, and the bot's id is not secret at all. We fixed the token, then rotated it. That takes two minutes:

1. In BotFather, `/revoke` the token and take the new one. The old one stops working at once.
2. Put the new value in the Kubernetes Secret, read from the terminal so it never reaches shell history:
   ```bash
   read -rs T && kubectl -n <namespace> patch secret <name> --type merge \
     -p "{\"stringData\":{\"TELEGRAM_BOT_TOKEN\":\"$T\"}}"; unset T
   ```
3. Restart the pod. Environment variables from a Secret are read when a container starts, so a running pod keeps the old value until it restarts.

Once a credential has been printed somewhere you don't control, replacing it is cheaper than tracking down every copy. Logs are copied, shipped and kept. Afterwards we searched the cluster for the new token: it is in its Secret and nowhere else, including Helm's own records of the release.

**What the pod can reach.** One more thing deserves attention, and we will be plain that ours does not have it yet: an egress policy. By default a Kubernetes pod may connect anywhere. An agent with a shell can therefore fetch any web page, and send whatever it holds to any address. The risk is less a stranger than a page: text the agent reads can carry instructions, and an agent that can reach anything can be talked into sending something somewhere. An egress policy turns "anywhere" into a short list: Telegram's API, your model, your tools. It is worth writing before you give an agent more reasons to act on its own.

It is fiddlier than it sounds. A plain NetworkPolicy matches IP addresses, not names, and Telegram's addresses are Telegram's to change. Hermes even looks up fallback addresses over DNS-over-HTTPS when the usual ones fail. So check what your network plugin can match before you promise yourself a one-line fix.

## The code

Hermes runs from a chart, and the chart reaches the cluster through Flux's helm-controller. A `HelmRelease` describes the release in git: the chart, its version, its values. The controller makes the release match. Nobody runs `helm upgrade` by hand, and nobody needs `helm history` to find out what is running.

The chart itself comes from an OCI registry, which is Flux RFC-0002 (Helm charts from container registries) at work. Helm charts used to be served from an HTTP site, very often GitHub Pages, the same kind of host as this blog, with an `index.yaml` at the top listing every version of every chart in the repository. Every client downloaded the whole file to find one chart, and the file only ever grew. That does not scale, and we don't miss it. In a registry, each chart version is an artifact at a tag with a digest, and the client asks for exactly the one it wants. Ours is also signed by the CI that built it.

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: hermes-agent
  namespace: flux-system
spec:
  url: oci://ghcr.io/urmanac/hermes-agent
  ref:
    tag: 0.1.0
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: hermes
spec:
  chartRef:
    kind: OCIRepository
    name: hermes-agent
    namespace: flux-system
  values:
    extraEnv:
      - name: TELEGRAM_BOT_TOKEN
        valueFrom:
          secretKeyRef:
            name: hermes-telegram
            key: TELEGRAM_BOT_TOKEN
            optional: true
      # TELEGRAM_ALLOWED_USERS and TELEGRAM_HOME_CHANNEL, the same way
```

(Trimmed: intervals, the layer selector and the other values are in the real file.)

Two details carry the security story from the previous section into the YAML. **The release names the Secret and never holds the value**, so the HelmRelease can be published, and Helm's release records stay clean. **`optional: true` makes Telegram a switch**: without the Secret the pod starts without the gateway and the release is still healthy; create the Secret and restart, and it connects.

Hermes was first installed by hand. We gave the HelmRelease the same release name and namespace, and helm-controller took over the existing release as an ordinary upgrade, keeping its history and its volume, the agent's memory included.

## Where to find it

| What | Where |
|---|---|
| Hermes Agent | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
| The Hermes Agent chart, published as an OCI artifact | [urmanac/hermes-agent](https://github.com/urmanac/hermes-agent) |
| Flux RFC-0002, Helm charts from OCI registries | [fluxcd/flux2, rfcs/0002-helm-oci](https://github.com/fluxcd/flux2/tree/main/rfcs/0002-helm-oci) |
| helm-controller and the HelmRelease API | [fluxcd.io/flux/components/helm](https://fluxcd.io/flux/components/helm/) |
