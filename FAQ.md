# FAQ

**Does the server render the game?**<br>
The game runs on the Deck under umu and Proton. The server provides metadata and game bytes. [Architecture](https://github.com/hffgzktbcc-blip/deckstream/wiki/Architecture)

**Which storage backend should I start with?**<br>
The documented end-to-end route is a library HTTP API plus WebDAV. The repository includes a reference API server. Additional protocols mentioned in the contributor guide describe the project's design direction. [Storage API](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/docs/STORAGE_API.md)

**Why is my first launch slow?**<br>
An empty cache and absent profile can make startup depend on many remote reads. Compare time to Proton start, title screen and usable controls separately. [Evidence and Limits](https://github.com/hffgzktbcc-blip/deckstream/wiki/Evidence-and-Limits)

**Does DeckStream use local disk space?**<br>
Yes. The VFS cache, optional write layer, Proton data and installed titles can occupy local storage. The planner can route supported archives or installers to a local installation. [Architecture](https://github.com/hffgzktbcc-blip/deckstream/wiki/Architecture)

**Will every game work?**<br>
Results depend on the executable layout, game writes, Proton behavior and storage performance. Consult the logs and doctor for the failing stage. [Testing and Reproduction](https://github.com/hffgzktbcc-blip/deckstream/wiki/Testing-and-Reproduction)

**Why does the queue work locally and lose jobs on Vercel?**<br>
Configure the Redis REST URL and token. The in-memory fallback lives inside each function instance. [Getting Started](https://github.com/hffgzktbcc-blip/deckstream/wiki/Getting-Started)

**Is Decky required?**<br>
Decky adds an optional Gaming Mode panel. The web companion and Deck service are the main setup path. [Getting Started](https://github.com/hffgzktbcc-blip/deckstream/wiki/Getting-Started)
