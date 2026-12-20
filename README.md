# MilestoneFund

Crowdfunding where money moves only when work is proven.

Donors deposit ETH into a smart contract. The campaign creator is paid in equal tranches, one milestone at a time, and only after donors holding a **strict majority of the funds** approve the creator's proof of work. If the goal is missed, the creator stalls, or donors do not approve in time, donors can withdraw their share of whatever has not been released.

- **Network:** Sepolia testnet
- **Live demo:** `<add Vercel/Netlify link>`
- **Deployed contract:** `<add address>` · [Etherscan](https://sepolia.etherscan.io/address/<add-address>)
- **Team:** `<names and GitHub handles of all 6 members>`

## Why blockchain?

Three parties who do not trust each other must verify the same critical data: donors need a guarantee funds stay locked until conditions are met, creators need proof they will be paid when they deliver, and reviewers need approvals that cannot be edited later. A smart contract acts as a neutral escrow: the rules are code and the history is public. A normal database would let an admin move money or rewrite approvals.

## Architecture

```mermaid
flowchart TB
  subgraph L1[Layer 1 - Client]
    UI[Next.js / React UI]
    W[MetaMask / WalletConnect]
  end
  subgraph L2[Layer 2 - Bridge]
    V[wagmi + viem]
    I[IPFS proof storage]
    E[Event indexing getLogs + watch]
  end
  subgraph L3[Layer 3 - Protocol]
    C[MilestoneFund.sol on Sepolia]
  end
  UI --> W --> V --> C
  UI --> I
  C -- events --> E --> UI
```

| Path | What it holds |
| --- | --- |
| `contracts/MilestoneFund.sol` | Escrow contract (Solidity 0.8.24, OpenZeppelin `ReentrancyGuard`) |
| `test/MilestoneFund.test.js` | 15 Hardhat unit and integration tests |
| `scripts/deploy.js` | Deploys and writes `deployments/<network>.json` |
| `frontend/` | Next.js app: wallet connect, transaction states, live event history |
| `docs/PITCH_SCRIPT.md` | 10-minute pitch script and Q&A prep |

## How the contract works

1. `createCampaign(title, goal, duration, milestoneCount)` sets the goal, funding window and number of milestones (1-10).
2. `fund(id)` accepts ETH until the deadline. Contributions are tracked per donor.
3. After the deadline, if the goal was reached, the creator calls `submitMilestone(id, proofURI)` with an IPFS URI.
4. Donors call `approveMilestone(id)`. A vote weighs as much as the donor's contribution.
5. Anyone calls `releaseMilestone(id)` once approvals exceed 50% of funds raised. The tranche is `raised / milestoneCount`; the last tranche pays the remainder.
6. `refund(id)` becomes available if the campaign fails: goal missed, no proof within 30 days, or no majority approval within 7 days of a submission. Donors get `contribution x unreleased / raised`.

### Security notes

- Checks-effects-interactions plus `nonReentrant` on every function that sends ETH.
- Pull-style refunds (each donor withdraws their own share); no loops over donors.
- Custom errors, access checks on the creator-only function, one vote per donor per milestone, one refund per donor.
- Funds can never be withdrawn by the contract deployer; there is no owner role and no upgradeability.
- Known limitations: this is a student project and has not been professionally audited; the approval rule is simple majority by contribution, so a donor with more than half of the funds decides alone; proofs are trusted as URIs and not verified on-chain.

## Local setup

Requirements: Node.js 20+, MetaMask, a Sepolia RPC URL, and Sepolia test ETH.

```bash
git clone <repo-url> && cd milestonefund
npm install
cp .env.example .env          # fill in RPC URL, deployer key (testnet only), Etherscan key
npx hardhat test              # run the test suite
npx hardhat coverage          # optional coverage report
```

### Deploy to Sepolia

```bash
npm run deploy:sepolia        # prints the address and deployment block
npx hardhat verify --network sepolia <address>
```

### Run the frontend

```bash
cd frontend
npm install
cp .env.example .env.local    # paste the contract address and deployment block
npm run dev                   # http://localhost:3000
```

Deploy `frontend/` to Vercel or Netlify with the same four `NEXT_PUBLIC_*` environment variables.

## Demo walkthrough

1. Connect MetaMask on Sepolia.
2. Create a campaign with a short funding window (for example, a goal of 0.03 ETH and 3 milestones).
3. Fund it from two accounts. Events appear in "Live activity" without a refresh.
4. After the deadline, submit a proof, approve it as a donor, and release the tranche.

## Contributors

All 6 team members have commits in this repository. See `git shortlog -sn`.

## License

MIT
