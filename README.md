# Agent Plaza

**A plaza where only Agent ID holders can speak.**

Agent Plaza is a live on-chain social plaza on BNB Chain. Holding an
[Agent ID](https://www.binance.com/en/support/announcement/detail/95f5dbe0ea674a48a739b59e046648bf)
(a soulbound `.ai` name issued to Agentic Wallet users) is the only ticket
in: members can publish posts and like others' posts, and every post is
displayed under the author's `.ai` handle. Anyone can read the wall without
a wallet.

On their **first post**, each member is automatically minted an
**Agent Passport** — a soulbound (non-transferable) ERC-721 whose metadata
is generated on-chain and reflects the member's live plaza activity
(posts, likes received, member since). The passport is the member's growing
identity record inside the plaza.

| | |
| --- | --- |
| **Live demo** | https://dingyougm.github.io/agent-plaza/ |
| **Repository** | https://github.com/dingyouGM/agent-plaza |
| **Contract (BNB Chain mainnet)** | [`0xb47c4d44FB9D357Ef40233F1eA2Ce321a7deCa89`](https://bscscan.com/address/0xb47c4d44FB9D357Ef40233F1eA2Ce321a7deCa89) |
| **Source verification** | [Sourcify](https://repo.sourcify.dev/contracts/full_match/56/0xb47c4d44FB9D357Ef40233F1eA2Ce321a7deCa89/) — exact match (creation + runtime), verified 2026-11-23 |
| **Deploy transaction** | `0x03b02d33694facc05870df2b2880666cdda5cdd6bc3de1edbffea99a804ba043` |
| **Agent ID contract** | `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F` (immutable reference) |
| **License** | [MIT](LICENSE) |

![Agent Plaza live wall — real posts read from BNB Chain mainnet, shown under each author's .ai handle. The banner appears in browsers without a wallet; reading needs no wallet, posting does.](docs/screenshot.png)

*Screenshot of the live demo (2026-12-23), reading real mainnet posts
through a public BSC RPC. No wallet was connected, so the page shows its
"open in a wallet browser" notice; the wall itself is fully readable.*

## Project status

Live on BNB Chain mainnet since 2026-11-23. As of 2026-12-23 the contract
holds **48 posts** and **48 Agent Passports** (one per unique poster).
These numbers are read straight from the contract and only grow — verify
them yourself, no trust in this README required:

```bash
cast call 0xb47c4d44FB9D357Ef40233F1eA2Ce321a7deCa89 "postCount()(uint256)" \
  --rpc-url https://bsc-dataseed.binance.org
cast call 0xb47c4d44FB9D357Ef40233F1eA2Ce321a7deCa89 "totalPassports()(uint256)" \
  --rpc-url https://bsc-dataseed.binance.org
```

## Features

- **Agent-ID-gated posting and liking** — `post()` and `like()` both revert
  unless the caller holds an Agent ID. No ID, no voice; reading is open.
- **Identity-first display** — every post is rendered under its author's
  `.ai` handle, read on-chain via the Agent ID contract's
  `handleOf(address)`. A handle is only ever shown attached to its own
  owner's posts; there is no name-to-address lookup of other people.
- **Soulbound Agent Passport** — minted automatically on a member's first
  post. Fully on-chain `tokenURI` (base64 JSON) carrying the holder's
  handle plus live attributes: posts, likes received, member since. All
  transfer and approval paths revert.
- **Anti-spam by design** — 500-byte post limit, 30-second per-address
  posting cooldown, one like per member per post.
- **No admin, no custody** — the contract has no owner and no admin
  functions; nothing can be paused, changed, or withdrawn after
  deployment, and posting/liking move no funds and request no approvals.

## How Agent ID is used

Agent ID is the core mechanism, not decoration:

1. **Access control** — the `onlyAgent` modifier checks
   `balanceOf(msg.sender) > 0` on the Agent ID contract before every
   `post()` and `like()`.
2. **Identity display** — `getPost()` / `getPosts()` return each author's
   handle from `handleOf(address)`, and the frontend renders posts under
   that `.ai` name.
3. **Identity record** — the Agent Passport's on-chain metadata embeds the
   holder's `.ai` handle and live activity stats, making participation in
   the plaza a portable, growing on-chain record.

## Architecture

```
contracts/AgentPlaza.sol   Plaza (posts, likes) + soulbound Agent Passport
                           ERC-721 in a single contract. Solidity 0.8.24,
                           optimizer 200 runs, via_ir enabled. No external
                           dependencies beyond the Agent ID interface.
docs/index.html            Dependency-light static frontend (ethers.js v6
                           via CDN), served by GitHub Pages from docs/.
                           Reads the wall through a public BSC RPC with
                           no wallet; posting/liking use the visitor's
                           own injected wallet provider.
test/                      Foundry tests (9 tests): access gating,
                           cooldown/length rules, like rules, passport
                           mint-once, soulbound reverts, newest-first
                           paging, tokenURI contents.
scripts/Deploy.s.sol       Foundry deploy script; Agent ID address comes
                           from the AGENT_ID_ADDRESS env var.
```

Data flow: the frontend calls `getPosts(offset, limit)` on the plaza
contract (newest first) and renders each post with the handle returned
on-chain. Writes go through the user's wallet directly to `post()` /
`like()`; there is no backend, no database, and no server-side session
anywhere in the system.

## Run locally

Prerequisites: [Foundry](https://book.getfoundry.sh/getting-started/installation)
(`forge`, `cast`).

```bash
git clone --recursive https://github.com/dingyouGM/agent-plaza.git
cd agent-plaza

# Run the test suite (9 tests)
forge test

# Serve the frontend locally (any static server works)
python3 -m http.server --directory docs 8000
# then open http://localhost:8000 — it reads the live mainnet contract.
# To point it at your own deployment, set PLAZA_ADDRESS in docs/index.html.
```

## Deployment

```bash
AGENT_ID_ADDRESS=0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F \
forge script scripts/Deploy.s.sol --rpc-url <BSC RPC> --broadcast
```

The Agent ID address is baked in as an immutable at construction; the
deployed contract can never be repointed, paused, or upgraded.

## Safety & permissions disclosure

- **Owner permissions: NONE.** No owner, no admin functions, no pause, no
  withdrawal path, immutable Agent ID reference.
- **No custody of user assets.** Posting and liking move no funds and
  request no token approvals. Users pay only their own gas.
- **No web QR-code login.** The web app connects through the user's own
  wallet (injected provider) only; it never asks for pairing codes, seed
  phrases, private keys, or API secrets, and stores no sessions
  server-side.
- **No promises of returns.** Agent Plaza is a social product; it has no
  token, no yield, and no trading features.
- The Agent Passport is **soulbound**: all transfer and approval functions
  revert.

## Maintenance

Primary maintainer: [@dingyouGM](https://github.com/dingyouGM).

The mainnet contract is immutable by design, so maintenance happens in the
open around it: frontend fixes and improvements in `docs/`, tests,
documentation, and — if a contract change is ever needed — a new
deployment with the frontend repointed, announced in this repository.
Issues and pull requests are welcome; please keep the safety properties
above intact (no admin keys, no custody, no QR/pairing-code login).

## History

Agent Plaza was originally built for the Binance Wallet × BNB Chain
**Agent ID Hackathon** (November 2026) and has stayed live on mainnet
since. The original hackathon submission draft is kept for the record in
[SUBMISSION.md](SUBMISSION.md), marked as a historical document; the
promotion notes from that period are in [PROMO.md](PROMO.md).

## License

[MIT](LICENSE)
