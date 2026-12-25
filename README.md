# ChipBack

**Group money that no treasurer can run off with.** One member can save everyone's money.

- Live app: [chipback.vercel.app](https://chipback.vercel.app) (testnet, free test money)
- Demo video, 99 seconds: [YouTube](https://youtu.be/wZlsbRC1CcE)
- Contract: [`CAEGFIRF…VFZMX`](https://stellar.expert/explorer/testnet/contract/CAEGFIRFOOPXOEFP5E5WOBNH33TCVQEI2C5BJ5YFSISTJDBGOJJVFZMX) on the Stellar testnet
- A finished collection: [number 27](https://chipback.vercel.app/collections/27), where one member chipped back and everyone was refunded

## What it does

For clubs, class associations, unions, estates and churches that collect money again and
again.

1. An officer opens a collection: an amount per member, a target, a deadline and how long
   payouts must wait.
2. Members pay into a smart contract on Stellar. No officer ever holds the money.
3. **Target missed:** everyone gets their money back.
4. **Target reached:** two officers can approve a payout, but it waits first.
5. **Chip back:** while it waits, any member who paid can take back their share of what is
   left.
6. If that takes the collection below its target, it closes for good. The payout can never
   be sent, and everyone else is refunded automatically.

Members sign up with a fingerprint, face or screen lock (a passkey) and pay no network fees.

## What is in here

| Folder | What it is | Made with |
|---|---|---|
| [contracts](contracts) | Holds the money and enforces every rule | Rust, Soroban |
| [web](web) | The app | Next.js, Smart Account Kit |
| [backend](backend) | Pays network fees, serves history, sends alerts and refunds. It never holds members' money or keys | Fastify, Postgres |
| [docs](docs) | [The rules and pseudocode](docs/ALGORITHM.md), [the architecture](docs/ARCHITECTURE.md) | Markdown |

## Run it

The quickest way is the [live app](https://chipback.vercel.app): create a wallet and press
**Test money**.

To run it on your computer you need Node 24, pnpm 11 and [Rust](https://rustup.rs). Start
the backend first, because it pays the network fees:

```sh
cd backend
pnpm install
cp .env.example .env    # then put a free testnet key in RELAYER_API_KEY
pnpm dev                # http://localhost:3001
```

Get the key at <https://channels.openzeppelin.com/testnet/gen>. History, names, alerts and
automatic refunds also need a database: see [the backend's README](backend/README.md).
Then, in a second terminal:

```sh
cd web
pnpm install
cp .env.example .env.local
pnpm dev                # http://localhost:3000
```

Both use the contract that is already on testnet, so you do not need to deploy one.

## Test it

```sh
cd contracts && cargo test
cd web && pnpm test        # after pnpm install
cd backend && pnpm test    # after pnpm install
```

[Every push runs these](.github/workflows/ci.yml), with linting, type checks and builds. The
web app also has browser tests that send real testnet transactions: see
[its README](web/README.md#check-your-work).

## Limits

- Testnet and test money only. The contract has **not been audited**.
- If nobody reacts during the wait, the payout goes ahead.
- The rule protects the target. When more people pay than the target needs, officers can
  keep asking until enough members leave.
- Money that was already spent cannot come back. Only what is left is shared out.
- Nobody checks names, so the app always shows the wallet address beside them.

[All known limits](contracts/README.md#limits)

## Where it was built

We worked in four repositories and brought them together here with their full history:
[contracts](https://github.com/ChipBack/tallypot-contracts),
[web](https://github.com/ChipBack/tallypot-web),
[backend](https://github.com/ChipBack/tallypot-backend) and
[docs](https://github.com/ChipBack/tallypot-docs). The pull requests and issues are there,
and the live app and backend are deployed from there. The product was first called Tallypot,
so some names still say that.

## License

[MIT](LICENSE)
