# Contributing

Start from a fork and branch from `main`. [Repository contributor guide](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/CONTRIBUTING.md)

| Contribution | What to include |
|---|---|
| Setup or docs fix | The step that was unclear and how you verified the corrected instruction. |
| Storage integration | A focused change against the documented contract. Keep private providers and hosts out of the core. [API contract](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/docs/STORAGE_API.md) |
| Runtime or planning fix | A focused test under `scripts/`, an input that reproduces the problem, and device telemetry if the claim is about a device. |
| Decky panel change | Rebuild `decky/DeckStream.zip` using `bash scripts/build_decky.sh`. CI compares the rebuilt contents with the committed archive. |
| Shipped daemon change | Refresh the manifest with `python3 scripts/make_manifest.py` and run `npm test`. Signing and trust are covered separately. [Manifest tool](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/scripts/make_manifest.py) |

Open a focused pull request with the behavior changed, verification commands, results, and skipped checks. Use [GitHub Issues](https://github.com/hffgzktbcc-blip/deckstream/issues) for a reproducible bug report. For launch or performance reports, use the evidence checklist in [Testing and Reproduction](https://github.com/hffgzktbcc-blip/deckstream/wiki/Testing-and-Reproduction).
