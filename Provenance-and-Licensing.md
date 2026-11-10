# Provenance and Licensing

The checked-in license contains the MIT grant and a project-specific disclaimer. The bundled Barlow font files have their own OFL notice. Tools used at runtime have their own terms. Keep applicable notices when redistributing an artifact. [Repository license](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/LICENSE) · [Barlow notice](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/fonts/OFL-Barlow.txt)

## Content boundaries

Use games and storage you are authorized to access. DeckStream manages a user-supplied library and can show Steam store metadata. The project excludes torrent and warez indexing, DRM circumvention, and proprietary console ROM runners from contribution scope. Game files are served from the configured storage. [Contributor rules](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/CONTRIBUTING.md) · [Storage contract](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/docs/STORAGE_API.md)

## Credentials and integrity

- The site uses a shared queue password. Storage credentials are separate and the app stores settings in browser local storage. The Deck stores storage settings in `~/.config/deckstream/storage.conf` with mode 600. [README security notes](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/README.md#security)
- The installer checks shipped files against the manifest hashes. Those hashes detect byte changes relative to the manifest. Signed self-update uses separately configured trust. Use a deployment you control and keep its credentials private. [Installer](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/daemon/install.sh) · [Manifest tool](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/scripts/make_manifest.py)
- File links are constrained to the configured storage host and explicitly allowed extra HTTPS hosts. Report suspected credential exposure privately where possible and omit secrets from public issues and reports. [Host validation](https://github.com/hffgzktbcc-blip/deckstream/blob/4919033ffbc88cc4d817075da30bac670ead08cd/api/_lib.js)
