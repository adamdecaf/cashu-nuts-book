# cashu-nuts-book

The [Cashu Notation, Usage, and Terminology (NUTs)](https://github.com/cashubtc/nuts), compiled into a readable book.

NUTs are the community's specs for Chaumian ecash on Bitcoin. Upstream they live as numbered markdown files. This project leaves that text alone, groups related NUTs into chapters, and builds an ebook from the result.

The book is compiled by Adam Shannon. The NUTs are written by their original authors. Cover image by [@stl1988](https://github.com/stl1988), generated with Seedream v4.

![The web reader, with a chapter list on the left and NUT-00 on the right](images/web-reader.png)

## Get the book

- Read online: [adamdecaf.github.io/cashu-nuts-book](https://adamdecaf.github.io/cashu-nuts-book/) ([contents](https://adamdecaf.github.io/cashu-nuts-book/book/))
- [ePUB](https://github.com/adamdecaf/cashu-nuts-book/raw/master/cashu-book.epub)
- [PDF](https://github.com/adamdecaf/cashu-nuts-book/raw/master/cashu-book.pdf)

## What's inside

Chapters, not NUT numbers:

1. Core protocol — cryptography, mint keys, keysets, mint info (mandatory)
2. Minting, melting, and swapping — the three verbs, plus fees, batching, and mint error codes
3. Proofs, restore, and wallet state — state checks, DLEQ, deterministic secrets
4. Spending conditions — P2PK, HTLCs, pay-to-blinded-key
5. Lightning and other payment methods — BOLT11, BOLT12, HTTP 402, on-chain
6. Requests and user experience — QR codes and payment requests
7. Realtime and authentication — WebSockets, clear and blind auth
8. Nostr integration — mint backup

NUTs 00–06 and NUT-20 are mandatory for wallets and mints. Later chapters are optional. NUT-11, NUT-12, and NUT-14 are included in their legacy form, which pre-v3 keysets still use.

## Other books

Same idea, different specs. The spec text in each book is unchanged from upstream.

- [Nostr Book of NIPs](https://github.com/adamdecaf/nostr-book) ([read](https://nostr-book.org/))
- [Lightning Book of BOLTs](https://github.com/adamdecaf/lightning-bolt-book) ([read](https://adamdecaf.github.io/lightning-bolt-book/))
- [Bitcoin Book of BIPs](https://github.com/adamdecaf/bitcoin-bips-book) ([read](https://adamdecaf.github.io/bitcoin-bips-book/))

## Contributing

Display, grouping, and wrapping-prose improvements are welcome.

Do **not** edit files under `nuts/`. That tree is a clone of [cashubtc/nuts](https://github.com/cashubtc/nuts). If a NUT is wrong, unclear, or out of date, send the change upstream.

Editorial wrapping lives in `include/`. Reading order lives in `scripts/create.sh`.

## Development

You need [pandoc](https://github.com/jgm/pandoc/blob/main/INSTALL.md). PDF uses [WeasyPrint](https://weasyprint.org/) when it is installed (`xelatex` is a fallback). On macOS:

```
brew install pandoc weasyprint
```

Clone this repo, then pull the NUTs and build:

```
make setup    # clones or updates cashubtc/nuts into ./nuts
make epub
make pdf
make html     # writes the web book into docs/book/
```

`make setup` also writes the upstream git commit into `include/git.md` so the book records which snapshot it was built from.

## License

The code that generates this book is public domain (see [LICENSE](LICENSE)). NUT content follows the license of [cashubtc/nuts](https://github.com/cashubtc/nuts).
