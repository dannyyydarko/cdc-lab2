# Notes

Team: Daniyal Shaken, Rauan Zhanauov



**How to run my image:** the image is public, no login needed. From this folder, start all three nodes:

```bash
IMAGE=ghcr.io/dannyyydarko/cdc-lab2:$(git rev-parse HEAD) docker compose up -d
curl -X POST localhost:8001/say -d '{"text": "hi"}'     # node-a
curl localhost:8003/log                                 # node-c shows it too
```

**One design decision and why:** everything a node sends to a peer (chat, store versions, money, snapshot
markers) goes through one numbered queue per peer. One background thread per queue repeats the oldest messages
until the peer confirms them, and the peer skips numbers it has already handled. If only the confirmation is
lost, the message is sent twice but handled once. The queue also keeps the order, and the Chandy-Lamport
snapshot needs that: money that arrives after a marker was sent after it, so it is not in flight. The price is
that one slow message delays everything behind it on that link. We accept this, because a cut stops the whole
link anyway.

**One bug I had, how I found it, and a link to the commit that fixed it:** TODO
