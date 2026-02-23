# Shirikia Platform — Developer Documentation

> **Version:** 1.0.0
> **Network:** Base Sepolia (Testnet)
> **API Base:** Configured via `VITE_API_BASE_URL` environment variable
> **Authentication:** Cookie-based sessions + localStorage token

---

## Table of Contents

1. [Platform Overview](#1-platform-overview)
2. [Authentication & User Management](#2-authentication--user-management)
3. [Shirikia DAO (MotherDAO) — Platform Governance](#3-shirikia-dao-motherdao--platform-governance)
4. [MotherDAO Finance — Personal Banking](#4-motherdao-finance--personal-banking)
5. [BuffetDAO — Investments](#5-buffetdao--investments)
6. [Mother Theresa (TeressaDAO) — Welfare & Donations](#6-mother-theresa-teressadao--welfare--donations)
7. [Wechezaji DAO — Community Savings (Saccos/Chamas)](#7-wechezaji-dao--community-savings-saccoschamas)
8. [Analytics](#8-analytics)
9. [Blockchain Configuration](#9-blockchain-configuration)
10. [Data Models Reference](#10-data-models-reference)

---

## 1. Platform Overview

Shirikia is a decentralized financial platform built on Base (Ethereum L2). It combines traditional API-driven features with on-chain smart contracts across four core modules:

| Module | Purpose | API | On-Chain |
|---|---|---|---|
| **Shirikia DAO (MotherDAO)** | Platform-wide governance | — | Governor + Token |
| **MotherDAO Finance** | Personal savings & loans | Yes | — |
| **BuffetDAO** | Investment packages & yield | Yes | Savings pool contract |
| **Mother Theresa (TeressaDAO)** | Welfare donations & distribution | Yes | Donation contract |
| **Wechezaji DAO** | Community chamas (SACCOs) | Yes | Governance + Token factories |

**Tech Stack:**
- **Frontend:** React 18 + TypeScript + Vite + Tailwind CSS + shadcn/ui
- **State Management:** TanStack React Query (server state), React hooks (local state)
- **Blockchain:** wagmi v2 + viem (Ethereum interaction)
- **API Client:** Axios with cookie-based auth

---

## 2. Authentication & User Management

### 2.1 API Endpoints

#### `POST /api/v1/user` — Register

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | User's display name |
| `email` | `string` | Yes | Email address |
| `password` | `string` | Yes | Account password |

**Response:** `{ status, message, data: { user } }`

---

#### `POST /api/v1/user/login` — Login

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | `string` | Yes | Email address |
| `password` | `string` | Yes | Account password |

**Response:** `{ status, message, data: { user, token } }`
Sets auth cookies and stores token in `localStorage`.

---

#### `GET /api/v1/user` — Get Current User Profile

**Auth:** Required
**Response:** `{ status, message, data: User }`

---

#### `PUT /api/v1/user` — Update Profile

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | No | New display name |
| `email` | `string` | No | New email address |

---

#### `PUT /api/v1/user/phone` — Update Phone

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `phone` | `string` | Yes | Phone number |

---

#### `GET /api/v1/user/logout` — Logout

Clears auth cookies. Removes `auth_token` from localStorage.

### 2.2 React Hooks

| Hook | Type | Description |
|---|---|---|
| `useLogin()` | Mutation | `(payload: LoginPayload) => Promise` |
| `useSignup()` | Mutation | `(payload: SignupPayload) => Promise` |
| `useUser()` | Query | Fetches current user profile |
| `useUpdateUser()` | Mutation | Updates user profile |
| `useUpdateUserPhone()` | Mutation | Updates phone number |
| `useLogoutUser()` | Mutation | Logs out and redirects to `/auth/login` |
| `useAuthGuard()` | Effect | Redirects to login if no token exists |

### 2.3 Interfaces

```typescript
interface LoginPayload {
  email: string;
  password: string;
}

interface SignupPayload {
  name: string;
  email: string;
  password: string;
}
```

---

## 3. Shirikia DAO (MotherDAO) — Platform Governance

The MotherDAO is the platform-wide governance system using OpenZeppelin Governor contracts on-chain.

### 3.1 Smart Contracts

| Contract | Address | File |
|---|---|---|
| MotherDAO Governor | `0x0a4e7420D1396A635B363B0D02b2E27B8005eBab` | `src/blockchain/motherDAO.ts` |
| MotherDAO Token (ERC20Votes) | `0x13b8a145bdFe0A2090e48213348D24F1Ec4e1983` | `src/blockchain/motherDAO.ts` |

### 3.2 Governor Functions (MOTHER_DAO_ABI)

#### Read Functions

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `state(proposalId)` | `uint256` | `uint8` (ProposalState enum) | Current state of a proposal |
| `proposalVotes(proposalId)` | `uint256` | `(againstVotes, forVotes, abstainVotes)` | Vote tally |
| `getVotes(account, timepoint)` | `address, uint256` | `uint256` | Voting power at timepoint |
| `hasVoted(proposalId, account)` | `uint256, address` | `bool` | Whether account voted |
| `proposalThreshold()` | — | `uint256` | Minimum tokens to propose |
| `quorum(timepoint)` | `uint256` | `uint256` | Required quorum |
| `votingDelay()` | — | `uint256` | Blocks before voting starts |
| `votingPeriod()` | — | `uint256` | Voting duration in blocks |

#### Write Functions

| Function | Parameters | Description |
|---|---|---|
| `propose(targets, values, calldatas, description)` | `address[], uint256[], bytes[], string` | Create a governance proposal |
| `castVote(proposalId, support)` | `uint256, uint8` | Vote (0=Against, 1=For, 2=Abstain) |
| `castVoteWithReason(proposalId, support, reason)` | `uint256, uint8, string` | Vote with reason text |
| `queue(targets, values, calldatas, descriptionHash)` | `address[], uint256[], bytes[], bytes32` | Queue a succeeded proposal |
| `execute(targets, values, calldatas, descriptionHash)` | `address[], uint256[], bytes[], bytes32` | Execute a queued proposal |
| `cancel(targets, values, calldatas, descriptionHash)` | `address[], uint256[], bytes[], bytes32` | Cancel a proposal |

#### Events

| Event | Parameters |
|---|---|
| `ProposalCreated` | `proposalId, proposer, targets[], values[], signatures[], calldatas[], voteStart, voteEnd, description` |
| `VoteCast` | `voter, proposalId, support, weight, reason` |
| `ProposalExecuted` | `proposalId` |
| `ProposalCanceled` | `proposalId` |
| `ProposalQueued` | `proposalId, etaSeconds` |

### 3.3 Token Functions (MOTHER_DAO_TOKEN_ABI)

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `balanceOf(account)` | `address` | `uint256` | Token balance |
| `delegate(delegatee)` | `address` | — | Delegate voting power |
| `getVotes(account)` | `address` | `uint256` | Current voting power |
| `getPastVotes(account, timepoint)` | `address, uint256` | `uint256` | Historical voting power |
| `transfer(to, amount)` | `address, uint256` | `bool` | Transfer tokens |
| `approve(spender, amount)` | `address, uint256` | `bool` | Approve spending |
| `mint(to, amount)` | `address, uint256` | — | Mint tokens (MINTER_ROLE) |
| `burn(amount)` | `uint256` | — | Burn own tokens |

### 3.4 Proposal States

| Value | State | Description |
|---|---|---|
| 0 | Pending | Waiting for voting delay |
| 1 | Active | Voting is open |
| 2 | Canceled | Proposal canceled |
| 3 | Defeated | Quorum not met or majority against |
| 4 | Succeeded | Passed, ready to queue |
| 5 | Queued | In timelock, awaiting execution |
| 6 | Expired | Timelock expired without execution |
| 7 | Executed | Successfully executed |

---

## 4. MotherDAO Finance — Personal Banking

Server-side personal savings and loan system managed through the API.

### 4.1 API Endpoints

#### Savings

##### `POST /api/v1/finance/savings/deposit` — Deposit Funds

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `amount` | `number` | Yes | Amount to deposit |

**Response:** `{ balance: number }`

---

##### `POST /api/v1/finance/savings/withdraw` — Withdraw Funds

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `amount` | `number` | Yes | Amount to withdraw |

**Response:** `{ balance: number }`

---

##### `GET /api/v1/finance/savings/balance` — Get Balance

**Auth:** Required
**Response:** `{ balance: number }` (includes last 20 transactions)

---

#### Loans

##### `POST /api/v1/finance/loans/request` — Request a Loan

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `amount` | `number` | Yes | Loan amount |
| `interestRate` | `number` | Yes | Interest rate (defaults to 5%) |
| `dueDate` | `string (ISO date)` | Yes | Repayment due date |
| `purpose` | `string` | No | Loan purpose description |

**Response:** `Loan` object

---

##### `GET /api/v1/finance/loans` — List My Loans

**Auth:** Required
**Response:** `Loan[]` — Only MotherDAO loans (saccoId: null)

### 4.2 React Hooks

| Hook | Type | Description |
|---|---|---|
| `useDepositMotherDaoSavings()` | Mutation | `({ amount }) => Promise<SavingsBalance>` |
| `useWithdrawMotherDaoSavings()` | Mutation | `({ amount }) => Promise<SavingsBalance>` |
| `useMotherDaoSavingsBalance()` | Query | Fetches current savings balance |
| `useRequestMotherDaoLoan()` | Mutation | `({ amount, interestRate, dueDate, purpose? }) => Promise<Loan>` |
| `useMotherDaoLoans()` | Query | Fetches user's MotherDAO loans |

### 4.3 Interfaces

```typescript
interface Loan {
  _id: string;
  userId: string;
  saccoId?: string;
  amount: number;
  interestRate: number;
  dueDate: string;
  repaidAmount: number;
  status: "pending" | "approved" | "rejected" | "paid";
  purpose?: string;
}

interface SavingsBalance {
  balance: number;
}
```

---

## 5. BuffetDAO — Investments

Dual-layer system: API-managed investment packages + on-chain USDC savings pool with yield.

### 5.1 API Endpoints (Investment Packages)

#### `GET /api/v1/investment/packages` — List Packages

**Auth:** Required
**Response:** `InvestmentPackage[]`

---

#### `POST /api/v1/investment/invest` — Create Investment

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `packageId` | `string` | Yes | Investment package ID |
| `amount` | `number` | Yes | Investment amount |

**Response:** `Investment` object

---

#### `GET /api/v1/investment/my-investments` — My Investments

**Auth:** Required
**Response:** `Investment[]`

### 5.2 React Hooks (API)

| Hook | Type | Description |
|---|---|---|
| `useInvestmentPackages()` | Query | Fetches all active investment packages |
| `useCreateInvestment()` | Mutation | `({ packageId, amount }) => Promise<Investment>` |
| `useMyInvestments()` | Query | Fetches user's investments |

### 5.3 Interfaces (API)

```typescript
interface InvestmentPackage {
  _id: string;
  name: string;
  minAmount: number;
  durationInDays: number;
  expectedReturnPercentage: number;
  description?: string;
  isActive: boolean;
}

interface Investment {
  _id: string;
  userId: string;
  packageId: string | InvestmentPackage;
  amount: number;
  startDate: string;
  maturityDate: string;
  status: "active" | "completed" | "withdrawn";
}
```

### 5.4 Smart Contract (On-Chain Savings Pool)

| Contract | Address | Decimals | File |
|---|---|---|---|
| BuffetDAO | `0xaE0acCA8F5cFe2224405860b044Af3EC06E45A3f` | — | `src/blockchain/BuffetDAO.ts` |
| bUSDC (Pool Token) | `0x94bcED6D10bF85fEd2509c45A0Ff716CF5c03d6c` | 6 | ERC20 |

> **bUSDC** is the pool receipt token. When a user deposits USDC into BuffetDAO, they receive an equivalent amount of bUSDC (1:1 at deposit time). On withdrawal, bUSDC is burned and the user receives their USDC principal plus accrued interest. bUSDC uses 6 decimals, matching USDC.

#### Read Functions

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `getPosition(user)` | `address` | `(principal, accruedInterest, lastUpdateTime)` | User's pool position |
| `balanceOfUnderlying(user)` | `address` | `uint256` | USDC value of user's pool tokens |
| `totalPrincipal()` | — | `uint256` | Total USDC deposited in pool |
| `annualRateBps()` | — | `uint256` | Current annual rate in basis points |
| `MAX_RATE_BPS()` | — | `uint256` | Maximum allowed rate (bps) |
| `MIN_DEPOSIT()` | — | `uint256` | Minimum deposit amount |
| `poolToken()` | — | `address` | bUSDC token contract (`0x94bcED6D10bF85fEd2509c45A0Ff716CF5c03d6c`) |
| `usdc()` | — | `address` | USDC token contract address |
| `owner()` | — | `address` | Contract owner |
| `pendingOwner()` | — | `address` | Pending ownership transfer |

#### Write Functions

| Function | Parameters | Description |
|---|---|---|
| `deposit(amount)` | `uint256` | Deposit USDC, receive equivalent bUSDC (1:1). Requires prior USDC approval. |
| `withdraw(tokenAmount)` | `uint256` | Burn bUSDC, receive USDC principal + accrued interest |

#### Events

| Event | Parameters |
|---|---|
| `Deposited` | `user, usdcAmount, tokensReceived` |
| `Withdrawn` | `user, usdcAmount, tokensBurned` |
| `InterestRateUpdated` | `oldRate, newRate` |
| `AdminWithdrawal` | `to, amount` |

---

## 6. Mother Theresa (TeressaDAO) — Welfare & Donations

Dual-layer: API for donation request management + on-chain USDC donation/distribution contract.

### 6.1 API Endpoints

#### `POST /api/v1/donation/request` — Create Donation Request

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `title` | `string` | Yes | Request title |
| `description` | `string` | Yes | Detailed description |
| `targetAmount` | `number` | Yes | Fundraising target |
| `deadline` | `string (ISO date)` | No | Campaign deadline |

**Response:** Created `DonationRequest` object

---

#### `GET /api/v1/donation/requests` — List Approved Requests

**Auth:** None (Public)
**Response:** `DonationRequest[]` — Only APPROVED requests

---

#### `GET /api/v1/donation/request/:id` — Get Request Details

**Auth:** None (Public)

| Parameter | Type | Location | Description |
|---|---|---|---|
| `id` | `string` | Path | Request ID |

**Response:** `DonationRequest` with requester info

---

#### `POST /api/v1/donation/donate` — Donate to a Request

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `requestId` | `string` | Yes | Target donation request ID |
| `amount` | `number` | Yes | Donation amount |
| `message` | `string` | No | Optional message |

---

#### `GET /api/v1/donation/request/:id/donations` — List Donations for Request

**Auth:** None (Public)

| Parameter | Type | Location | Description |
|---|---|---|---|
| `id` | `string` | Path | Request ID |

**Response:** Array of donation records

### 6.2 React Hooks (API)

| Hook | Type | Description |
|---|---|---|
| `useCreateDonationRequest()` | Mutation | `(payload) => Promise` |
| `useDonationRequests()` | Query | Fetches all approved donation requests |
| `useDonateToRequest()` | Mutation | `({ requestId, amount, message? }) => Promise` |

### 6.3 Smart Contract (On-Chain Donations)

| Contract | Address | File |
|---|---|---|
| MotherTheresa | `0xfC3D13A1a34Cf35D3891e937b4eD4fFf9496A2dF` | `src/blockchain/motherTheresaABI.ts` |

#### Read Functions

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `poolBalance()` | — | `uint256` | Available USDC in pool |
| `totalDonated()` | — | `uint256` | All-time donations received |
| `totalDistributed()` | — | `uint256` | All-time funds distributed |
| `getBeneficiaryCount()` | — | `uint256` | Number of beneficiaries |
| `getDonorCount()` | — | `uint256` | Number of unique donors |
| `getAllBeneficiaries()` | — | `address[]` | All beneficiary addresses |
| `getActiveBeneficiaries()` | — | `address[]` | Active beneficiary addresses |
| `getAllDonors()` | — | `address[]` | All donor addresses |
| `getBeneficiary(addr)` | `address` | `(reason, requested, received, remainingAmount, active)` | Beneficiary details |
| `getDonorInfo(addr)` | `address` | `(totalDonated, donationCount)` | Donor contribution details |
| `usdc()` | — | `address` | USDC token address |
| `owner()` | — | `address` | Contract owner |
| `pendingOwner()` | — | `address` | Pending ownership transfer |

#### Write Functions

| Function | Parameters | Description |
|---|---|---|
| `donate(amount)` | `uint256` | Donate USDC to the welfare pool |

> **Note:** Requires USDC approval to the MotherTheresa contract address first.

#### Events

| Event | Parameters |
|---|---|
| `DonationReceived` | `donor, amount` |
| `FundsDistributed` | `beneficiary, amount, reason` |
| `BeneficiaryAdded` | `beneficiary, reason, requestedAmount` |
| `BeneficiaryRemoved` | `beneficiary` |
| `BeneficiaryRequestUpdated` | `beneficiary, newAmount` |
| `AdminWithdrawal` | `to, amount` |

### 6.4 Interfaces

```typescript
interface DonationRequest {
  _id: string;
  title: string;
  description: string;
  targetAmount: number;
  raisedAmount: number;
  status: "pending" | "approved" | "rejected" | "completed";
  deadline?: string;
}
```

---

## 7. Wechezaji DAO — Community Savings (Saccos/Chamas)

Community-driven financial groups with both API management and on-chain governance capabilities.

### 7.1 API Endpoints

#### Sacco Management

##### `GET /api/v1/sacco` — List All Saccos

**Auth:** Required
**Response:** `Sacco[]`

---

##### `GET /api/v1/sacco/:id` — Get Sacco Details

**Auth:** Required

| Parameter | Type | Location | Description |
|---|---|---|---|
| `id` | `string` | Path | Sacco ID |

**Response:** `Sacco` object with members list

---

##### `POST /api/v1/sacco` — Create a Sacco

**Auth:** Required

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | Sacco name |
| `description` | `string` | Yes | Description |
| `isPrivate` | `boolean` | Yes | Whether joining requires approval |
| `tokenAddress` | `string` | No | On-chain governance token address |
| `chamaAddress` | `string` | No | On-chain governor contract address |

**Response:** `Sacco` object. Creator becomes first member.

---

##### `POST /api/v1/sacco/:id/join` — Join a Sacco

**Auth:** Required

| Parameter | Type | Location | Description |
|---|---|---|---|
| `id` | `string` | Path | Sacco ID |

- **Public Sacco:** Joins immediately → `200`
- **Private Sacco:** Creates a join request → `201`

---

##### `PUT /api/v1/sacco/:id` — Update Sacco (Creator Only)

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | No | New name |
| `description` | `string` | No | New description |
| `isPrivate` | `boolean` | No | Toggle privacy |

---

##### `PUT /api/v1/sacco/:id/privacy` — Toggle Privacy (Creator Only)

| Parameter | Type | Required | Description |
|---|---|---|---|
| `isPrivate` | `boolean` | Yes | New privacy setting |

---

##### `DELETE /api/v1/sacco/:id` — Delete Sacco (Creator Only)

Safety check: Cannot delete if non-creator members exist with funds or active loans.

---

##### `DELETE /api/v1/sacco/:id/members/:memberId` — Remove Member (Creator Only)

Cannot remove self. Cannot remove member with active loans or savings.

---

#### Join Requests (Private Saccos)

##### `GET /api/v1/sacco/:id/requests` — List Join Requests (Creator Only)

**Response:** `SaccoJoinRequest[]` — Pending requests

---

##### `PUT /api/v1/sacco/:id/requests/:requestId` — Respond to Join Request (Creator Only)

| Parameter | Type | Required | Description |
|---|---|---|---|
| `status` | `"approved" \| "rejected"` | Yes | Decision |

---

#### Savings

##### `POST /api/v1/sacco/:id/savings/deposit` — Deposit into Sacco

**Auth:** Member only

| Parameter | Type | Required | Description |
|---|---|---|---|
| `amount` | `number` | Yes | Deposit amount |

**Response:** `Savings` object with updated balance

---

#### Loans

##### `POST /api/v1/sacco/:id/loans/request` — Request Sacco Loan

**Auth:** Member only

| Parameter | Type | Required | Description |
|---|---|---|---|
| `amount` | `number` | Yes | Loan amount |
| `packageId` | `string` | Yes | Loan package to use |

---

##### `PUT /api/v1/sacco/:id/loans/:loanId/approve` — Approve Loan (Creator Only)

Validates loan belongs to sacco and is pending.

---

#### Loan Packages

##### `POST /api/v1/sacco/:id/packages` — Create Loan Package (Creator Only)

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | Package name |
| `interestRate` | `number` | Yes | Interest rate percentage |
| `durationInMonths` | `number` | Yes | Repayment duration |
| `description` | `string` | Yes | Package description |

---

##### `GET /api/v1/sacco/:id/packages` — List Loan Packages

**Response:** `SaccoLoanPackage[]`

---

##### `PUT /api/v1/sacco/:id/packages/:packageId` — Update Package (Creator Only)

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | No | New name |
| `interestRate` | `number` | No | New rate |
| `durationInMonths` | `number` | No | New duration |
| `description` | `string` | No | New description |
| `isActive` | `boolean` | No | Toggle active state |

---

##### `DELETE /api/v1/sacco/:id/packages/:packageId` — Delete Package (Creator Only)

Cannot delete if used in active loans.

### 7.2 React Hooks (API)

| Hook | Type | Description |
|---|---|---|
| `useSaccos()` | Query | Fetches all saccos |
| `useSaccoById(id)` | Query | Fetches single sacco details |
| `useCreateSacco()` | Mutation | `({ name, description, isPrivate, tokenAddress?, chamaAddress? })` |
| `useJoinSacco()` | Mutation | `(saccoId) => Promise` |
| `useDepositSaccoSavings()` | Mutation | `({ id, payload: { amount } }) => Promise` |
| `useRequestSaccoLoan()` | Mutation | `({ id, payload: { amount, interestRate, dueDate } })` |
| `useApproveSaccoLoan()` | Mutation | `({ id, loanId }) => Promise` |
| `useSaccoJoinRequests(id)` | Query | Fetches pending join requests |
| `useApproveJoinRequest()` | Mutation | `({ saccoId, requestId }) => Promise` |
| `useRejectJoinRequest()` | Mutation | `({ saccoId, requestId }) => Promise` |
| `useToggleSaccoPrivacy()` | Mutation | `({ id, payload: { isPrivate } })` |
| `useRespondToJoinRequest()` | Mutation | `({ id, requestId, payload: { status } })` |
| `useRemoveSaccoMember()` | Mutation | `({ id, memberId }) => Promise` |

### 7.3 Smart Contracts (On-Chain Governance)

Each Wechezaji Sacco can optionally deploy on-chain governance via factory contracts:

#### Token Factory

| Contract | Address | File |
|---|---|---|
| WechezajiTokenFactory | `0x847c49169D35710425469a05F90e5f31D9CeF642` | `src/blockchain/WechezajiTokenFactory.ts` |

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `deployToken(name, symbol, amount, recipient, initialOwner)` | `string, string, uint256, address, address` | `address` | Deploy a new ERC20Votes governance token |
| `getDeployedTokens()` | — | `address[]` | All deployed token addresses |
| `getUserTokens(user)` | `address` | `address[]` | Tokens deployed by a user |
| `totalDeployedTokens()` | — | `uint256` | Total count of deployed tokens |

**Events:** `TokenDeployed(tokenAddress, name, symbol, owner)`

---

#### Chama (DAO) Factory

| Contract | Address | File |
|---|---|---|
| ChamaFactory | `0xAd0E802c1fB8EEA1d1F8403Ca93182B978C817De` | `src/blockchain/chamaFactoryABI.ts` |

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `deployDAO(name, token, votingDelay, votingPeriod, proposalThreshold, quorumNumerator)` | `string, address, uint48, uint32, uint256, uint256` | `address` | Deploy a new Governor + Timelock |
| `getDAOs(offset, limit)` | `uint256, uint256` | `DAORecord[]` | Paginated list of all DAOs |
| `getDeployerDAOs(deployer)` | `address` | `address[]` | DAOs deployed by address |
| `totalDAOs()` | — | `uint256` | Total deployed DAOs |

**Events:** `DAODeployed(dao, token, deployer, name, votingDelay, votingPeriod, proposalThreshold, quorumNumerator)`

---

#### Chama Governor (Per-Sacco Governance)

| Contract | Address | File |
|---|---|---|
| ChamaGovernor | *(deployed per sacco)* | `src/blockchain/chamaGovernance.ts` |

Each sacco's governor follows the same ABI as the MotherDAO Governor (OpenZeppelin Governor pattern).

| Function | Parameters | Description |
|---|---|---|
| `propose(targets, values, calldatas, description)` | `address[], uint256[], bytes[], string` | Create proposal |
| `castVote(proposalId, support)` | `uint256, uint8` | Vote (0/1/2) |
| `castVoteWithReason(proposalId, support, reason)` | `uint256, uint8, string` | Vote with reason |
| `queue(targets, values, calldatas, descriptionHash)` | `address[], uint256[], bytes[], bytes32` | Queue for execution |
| `execute(targets, values, calldatas, descriptionHash)` | `address[], uint256[], bytes[], bytes32` | Execute proposal |
| `state(proposalId)` | `uint256` | Get proposal state |
| `proposalVotes(proposalId)` | `uint256` | Get vote tally |
| `timelock()` | — | Get treasury/timelock address |

### 7.4 Governance React Hook

```typescript
useChamaGovernance(governorAddress?: string, tokenAddress?: string)
```

**Returns:**

| Property | Type | Description |
|---|---|---|
| `proposals` | `Proposal[]` | Fetched governance proposals |
| `isLoadingProposals` | `boolean` | Loading state |
| `treasuryBalance` | `bigint` | Timelock's token balance |
| `userBalance` | `bigint` | User's token balance |
| `userVotingPower` | `bigint` | User's current voting power |
| `timelockAddress` | `string` | Treasury/timelock contract |
| `fetchProposals()` | `() => void` | Re-fetch proposals |
| `propose(targets, values, calldatas, description)` | Function | Create proposal |
| `castVote(proposalId, support)` | Function | Cast vote |
| `castVoteWithReason(proposalId, support, reason)` | Function | Cast vote with reason |
| `queue(targets, values, calldatas, descriptionHash)` | Function | Queue for execution |
| `execute(targets, values, calldatas, descriptionHash)` | Function | Execute proposal |
| `isTxPending` | `boolean` | Transaction in progress |
| `txHash` | `string` | Last transaction hash |

### 7.5 Interfaces

```typescript
interface Sacco {
  _id: string;
  name: string;
  description: string;
  isPrivate: boolean;
  creatorId: string;
  members: string[];
  tokenAddress?: string;
  chamaAddress?: string;
}

interface SaccoJoinRequest {
  _id: string;
  saccoId: string;
  userId: string;
  user?: { _id: string; username: string; email: string };
  status: "pending" | "approved" | "rejected";
  createdAt: string;
}

interface SaccoLoanPackage {
  _id: string;
  saccoId: string;
  name: string;
  interestRate: number;
  durationInMonths: number;
  description: string;
  isActive: boolean;
}

interface Proposal {
  id: string;
  proposer: string;
  targets: string[];
  values: bigint[];
  signatures: string[];
  calldatas: string[];
  voteStart: bigint;
  voteEnd: bigint;
  description: string;
  state?: ProposalState;
  forVotes?: bigint;
  againstVotes?: bigint;
  abstainVotes?: bigint;
}
```

---

## 8. Analytics

All analytics endpoints accept optional date range filters.

### 8.1 API Endpoints

#### `GET /api/v1/analytics/motherdao` — MotherDAO Finance Analytics

| Query Param | Type | Required | Description |
|---|---|---|---|
| `startDate` | `string (date)` | No | Period start |
| `endDate` | `string (date)` | No | Period end |

**Response:**

```typescript
{
  totalMembers: number;
  currentTotalSettingsBalance: number;
  totalDepositedInRange: number;
  loans: {
    count: number;
    totalAmount: number;
    estimatedProfit: number;
    paidCount: number;
  };
  period: { start: string; end: string };
}
```

---

#### `GET /api/v1/analytics/buffetdao` — BuffetDAO Analytics

**Response:**

```typescript
{
  totalInvestments: number;
  count: number;
  activeCount: number;
  period: { start: string; end: string };
}
```

---

#### `GET /api/v1/analytics/wachezaji` — Wechezaji Analytics

| Query Param | Type | Required | Description |
|---|---|---|---|
| `startDate` | `string (date)` | No | Period start |
| `endDate` | `string (date)` | No | Period end |
| `saccoId` | `string` | No | Filter by specific sacco |

**Response:**

```typescript
{
  newSaccosCount: number;
  totalSaccoSavingsBalance: number;
  loans: { totalAmount: number; count: number };
  period: { start: string; end: string };
}
```

---

#### `GET /api/v1/analytics/teressa` — TeressaDAO Analytics

**Response:**

```typescript
{
  totalDonated: number;
  count: number;
  period: { start: string; end: string };
}
```

### 8.2 React Hooks

| Hook | Type | Description |
|---|---|---|
| `useMotherDaoAnalytics(params?)` | Query | MotherDAO finance metrics |
| `useBuffetDaoAnalytics(params?)` | Query | BuffetDAO investment metrics |
| `useWachezajiAnalytics(params?)` | Query | Wechezaji sacco metrics |
| `useTeressaDaoAnalytics(params?)` | Query | TeressaDAO donation metrics |

All accept optional `{ startDate?: string; endDate?: string }`.

---

## 9. Blockchain Configuration

### Network

| Property | Value |
|---|---|
| Chain | Base Sepolia (Testnet) |
| Chain ID | 84532 |
| RPC | Configured via wagmi |

### Contract Addresses Summary

| Contract | Address | Decimals | Module |
|---|---|---|---|
| MotherDAO Governor | `0x0a4e7420D1396A635B363B0D02b2E27B8005eBab` | — | Shirikia DAO |
| MotherDAO Token | `0x13b8a145bdFe0A2090e48213348D24F1Ec4e1983` | 18 | Shirikia DAO |
| BuffetDAO | `0xaE0acCA8F5cFe2224405860b044Af3EC06E45A3f` | — | BuffetDAO |
| bUSDC (Pool Token) | `0x94bcED6D10bF85fEd2509c45A0Ff716CF5c03d6c` | 6 | BuffetDAO |
| MotherTheresa | `0xfC3D13A1a34Cf35D3891e937b4eD4fFf9496A2dF` | — | TeressaDAO |
| WechezajiTokenFactory | `0x847c49169D35710425469a05F90e5f31D9CeF642` | — | Wechezaji |
| ChamaFactory | `0xAd0E802c1fB8EEA1d1F8403Ca93182B978C817De` | — | Wechezaji |
| ChamaGovernor | *(per-sacco deployment)* | — | Wechezaji |

### Token Standard

All governance tokens use the **ERC20Votes** standard (OpenZeppelin), supporting:
- Standard ERC20 operations (transfer, approve, transferFrom)
- Delegation-based voting (`delegate`, `getVotes`, `getPastVotes`)
- ERC2612 Permit (gasless approvals)
- Role-based minting (MINTER_ROLE)

### Wagmi Configuration

Located in `src/blockchain/config.ts`. Supports:
- Base mainnet
- Base Sepolia testnet
- Coinbase Wallet connector

---

## 10. Data Models Reference

### User

```typescript
{
  _id: string;
  name: string;
  email: string;
  password: string;    // hashed
  role: "user" | "admin";
  phone?: string;
  createdAt: string;
}
```

### Loan

```typescript
{
  _id: string;
  userId: string;
  saccoId?: string;    // null for MotherDAO loans
  amount: number;
  interestRate: number;
  dueDate: string;
  repaidAmount: number;
  status: "pending" | "approved" | "rejected" | "paid";
  purpose?: string;
}
```

### DonationRequest

```typescript
{
  _id: string;
  title: string;
  description: string;
  targetAmount: number;
  raisedAmount: number;
  status: "pending" | "approved" | "rejected" | "completed";
  deadline?: string;
}
```

### InvestmentPackage

```typescript
{
  _id: string;
  name: string;
  minAmount: number;
  durationInDays: number;
  expectedReturnPercentage: number;
  description?: string;
  isActive: boolean;
}
```

### Investment

```typescript
{
  _id: string;
  userId: string;
  packageId: string | InvestmentPackage;
  amount: number;
  startDate: string;
  maturityDate: string;
  status: "active" | "completed" | "withdrawn";
}
```

### Sacco

```typescript
{
  _id: string;
  name: string;
  description: string;
  isPrivate: boolean;
  creatorId: string;
  members: string[];
  tokenAddress?: string;
  chamaAddress?: string;
}
```

### SaccoLoanPackage

```typescript
{
  _id: string;
  saccoId: string;
  name: string;
  interestRate: number;
  durationInMonths: number;
  description: string;
  isActive: boolean;
}
```
