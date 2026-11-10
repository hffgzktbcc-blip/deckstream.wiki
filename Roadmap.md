# Roadmap

The [active delivery plan](https://github.com/hffgzktbcc-blip/deckstream/blob/main/PLAN.md) tracks priorities and acceptance evidence. The table below records the evidence gaps behind those priorities.

| Area | Recorded baseline | Evidence still needed |
|---|---|---|
| Own-storage deployment | The storage API, WebDAV runner and hosted tests are in the reviewed revision. | A retained end-to-end Deck run on that revision, from queue submission through usable controls. [Hosted test](https://github.com/hffgzktbcc-blip/deckstream/actions/runs/40287235671) |
| LAN and remote storage | Predecessor results cover one cloud WebDAV setup. | Matched LAN NAS and remote WebDAV measurements with comparable cache state and finish points. [README measurements](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/README.md#measured) |
| Startup optimization | Profile-based cache behavior and experimental exact fill and early launch controls exist. | Per-title comparison of bytes, launch milestones and any stalls with the same cache and network conditions. [Stream runner](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/daemon/stream-runner.sh) |
| Hedge proxy | Replay-rig observations and proxy tests exist. | On-Deck measurements for latency, request overhead and behavior under load. [Proxy tests](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/scripts/test_hedge_proxy.py) |
