# AETHER

A proof-of-work blockchain written from scratch in C++17. One person, one file,
zero external cryptographic libraries.

**Language:** English | [Русский](README.ru.md)

> **Статус (RU):** исследовательский / до-релиз. Консенсус работает, ноды
> синхронизируются, блоки находятся. Не готово для реальных средств.
> Полная русская версия — [README.ru.md](README.ru.md).

---

## ⚠️ Status

**Research / pre-release.** Consensus works, nodes sync, blocks are found.
But:

- no external audit;
- the genesis anchor is not pinned (`EXPECTED_GENESIS_HASH` is a placeholder);
- build verified only on Windows/MinGW;
- the whole chain and UTXO set live in RAM;
- ECDSA is not constant-time.

**Do not use for real funds.** Full lists: [Verified](#verified-by-running)
and [Known limitations](#known-limitations).

---

## Contents

1. [What this is](#what-this-is)
2. [What this is not](#what-this-is-not)
3. [Disclaimer about names](#disclaimer-about-names)
4. [Architecture](#architecture)
5. [Cryptography](#cryptography)
6. [Proof-of-Work: aeth_pow v1](#proof-of-work-aeth_pow-v1)
7. [Consensus parameters](#consensus-parameters)
8. [Difficulty retarget](#difficulty-retarget)
9. [Genesis and parameter commitment](#genesis-and-parameter-commitment)
10. [Economics and emission](#economics-and-emission)
11. [Vesting and forfeit](#vesting-and-forfeit)
12. [PoW + fee lottery](#pow--fee-lottery)
13. [Governance](#governance)
14. [Transactions and UTXO](#transactions-and-utxo)
15. [Wallet](#wallet)
16. [P2P protocol](#p2p-protocol)
17. [Observers: DOIS / Aegis / AntiAbuse](#observers-dois--aegis--antiabuse)
18. [Decoupling and Constitution](#decoupling-and-constitution)
19. [Build](#build)
20. [First run](#first-run)
21. [Data files](#data-files)
22. [Console keys](#console-keys)
23. [Two-node test network](#two-node-test-network)
24. [Verification protocol](#verification-protocol)
25. [Verified by running](#verified-by-running)
26. [Known limitations](#known-limitations)
27. [Threat model](#threat-model)
28. [Roadmap](#roadmap)
29. [Repository layout](#repository-layout)
30. [Credits and licenses](#credits-and-licenses)
31. [Feedback](#feedback)
32. [Why this exists](#why-this-exists)

---

## What this is

AETHER is an independent implementation of a UTXO blockchain. Not a fork of
Bitcoin Core, not a fork of anything. It uses published cryptographic
specifications and public consensus concepts, assembled into its own design.

Distinguishing decisions:

- **Memory-hard PoW.** Argon2d (RFC 9106) builds a 1 GiB dataset per epoch;
  every hash performs 65,536 random-walk steps over that dataset plus a 2 MiB
  scratchpad. Parameters chosen for a home CPU, not for a farm.
- **Own P2P.** `HI` / `CHAIN` / `LOC` / `REQBLK` / `BL` / `TX` / `ADDR` /
  `GADDR`. Not `inv` / `getdata` / `headers`.
- **PoW + fee lottery.** Mining does not stop after the first halving. A second
  layer activates: 80% of block fees go to a randomly selected miner of a
  historical block, 20% stay with whoever found the block.
- **60-year vesting.** 720 monthly slices, explicit claim by self-send,
  one-time forfeit of unclaimed slices to the ecosystem fund.
- **On-chain governance** over block size, minimum fee and tx count, with
  deposit, quorum, timelock and reorg-safe undo.
- **Zero external dependencies in the consensus path.** SHA-256, SHA-512,
  BLAKE2b, AES-256, Argon2d, RIPEMD-160, secp256k1, BIP39, HMAC, PBKDF2 —
  all in this file.

Slogan: **"Believe and Participate" / «Веруй и участвуй»**.

---

## What this is not

- **Not a fork.** No files were copied from Bitcoin Core, Bitweb, RinCoin, NKL
  or any other repository.
- **Not a Bitcoin competitor.** A different point in the design space.
- **Not a claim that memory-hard PoW blocks GPUs.** Argon2d at 1 GiB slows GPUs
  substantially but does not make them impossible. Only 8+ GiB per thread truly
  blocks GPUs — and that kills home machines. The trade-off is stated openly.
- **Not a new class of consensus.** Memory-hard PoW on UTXO already exists.
  This is one person's implementation of a known construction.
- **Not an investment product.** No tokenomics for sale, no listing roadmap,
  no yield promises.

---

## Disclaimer about names

The genesis allocation includes addresses labelled `Elon` and
`Bernhard Muller`.

**These are fictional labels.** They do not represent real people,
partnerships, affiliations, endorsements, or financial involvement of any kind.
Any coincidence with real individuals is unintended and is not a claim of
association.

The labels are placeholders for distribution roles, chosen for personal reasons
at the time of writing. Nothing more should be read into them.

---

## Architecture

One translation unit, ~15,000 lines, layers bottom-up:

```
platform (fs, getch, termios/select)
  ↓
crypto primitives
  sha512 → bip39 → sha256 → blake2b → aes → argon2 → ripemd160 → base58 → ecdsa
  ↓
PoW                          aeth_pow: dataset cache, scratch, walk
  ↓
difficulty                   U256, bits_to_target, retarget_bits, MTP
  ↓
structures                   Transaction, BlockHeader, Block, UTXO, merkle_root
  ↓
wallet                       walletcrypt (AES-CTR+HMAC), Wallet (BIP39)
  ↓
chain                        Blockchain: connect / rollback / reorg / rebuild
  ↓
observers                    DOIS, DOISManager, FairBanSystem, Decoupling
  ↓
mempool                      Mempool: fee-rate ordering, conflict, revalidate
  ↓
network                      Aegis, AegisShield, AntiAbuse, P2P
  ↓
miner                        Miner: N threads, nonce ranges
  ↓
application                  AetherNode: console, wallet, history
```

Key invariants:

- `pow_ok()` is the only place PoW is checked.
- `connectBlockInternal()` is the only place a block joins the chain.
- `next_work_required_unlocked()` is the only place difficulty is computed.
- `outpoint_key()` is the only place a UTXO key is formed.
- DOIS / Aegis / AntiAbuse **never** reject a block.

---

## Cryptography

All primitives implemented from published specifications. No reference
implementation source was copied.

| Primitive | Used for | Standard |
|---|---|---|
| SHA-256 | txid, merkle, block hash, addresses | FIPS 180-4 |
| SHA-512 | HMAC for PBKDF2 (BIP39, wallet encryption) | FIPS 180-4 |
| BLAKE2b | dataset seed/salt, scratchpad, final PoW hash | RFC 7693 |
| AES-256 | wallet encryption (CTR) | FIPS 197 |
| Argon2d | PoW dataset construction | RFC 9106, v0x13 |
| RIPEMD-160 | HASH160 for addresses | ISO/IEC 10118-3 |
| secp256k1 | ECDSA transaction signatures | SEC 2 |
| RFC 6979 | deterministic `k`, low-S normalisation | RFC 6979 |
| BIP39 | 12/24-word mnemonic → seed | BIP39 |
| PBKDF2-HMAC-SHA512 | seed from phrase (2048), key from password (200,000) | RFC 8018 |
| Base58Check | `AETH_…` address, version `0x17` | Bitcoin Base58 |

The AES S-box is not hard-coded: it is generated by inversion in GF(2⁸) followed
by the affine transform, on first use.

**Numerically verified:** `pow_hash` matches an independent implementation in
Python + `argon2-cffi` (see [test vectors](#test-vectors)). This confirms
Argon2d, BLAKE2b and the walk simultaneously.

**Not verified:** ECDSA signatures have not been compared vector-for-vector
against an external library. The signature format is custom (fixed 70 bytes,
limb order reversed relative to canonical secp256k1) — there is no compatibility
with external wallets, and none is claimed.

---

## Proof-of-Work: aeth_pow v1

### Parameters

| Parameter | Value |
|---|---|
| `EPOCH_SIZE` | 2048 blocks |
| `DS_KIB` | 1,048,576 KiB = **1 GiB** dataset |
| `SCRATCH_BYTES` | 2 MiB scratchpad per hash |
| `WALK` | 65,536 walk steps |
| Argon2d | `p=1`, `t=1`, `m=DS_KIB`, `tagLen=32`, `v=0x13` |

### Algorithm

```
height = LE32(hdr[80..83])
epoch  = height / EPOCH_SIZE

seed   = BLAKE2b-256("AETH-DS-v1" || LE32(epoch))
salt   = BLAKE2b-256("AETH-SALT" || seed)[0..15]
dataset= Argon2d(P=seed, S=salt, p=1, t=1, m=DS_KIB, tagLen=32)   # 1 GiB, cached per epoch

# scratchpad: 32,768 blocks of 64 bytes
for i in 0 .. SCRATCH_BYTES/64 - 1:
    scratch[i] = BLAKE2b-512("AETH-SC-v1" || hdr || LE32(i))

state = BLAKE2b-512("AETH-NW-v1" || hdr)

repeat WALK times:
    a  = LE64x8(state)
    iD = a[0] & (nD - 1)                  # nD = dataset_bytes / 64
    mix(a, LE64x8(dataset[iD]))
    iS = a[1] & (nS - 1)                  # nS = SCRATCH_BYTES / 64
    mix(a, LE64x8(scratch[iS]))
    scratch[iS] = LE64x8(a)
    state       = scratch[iS]

result = BLAKE2b-256("AETH-OUT-v1" || state || hdr)
accept if BE256(result) <= bits_to_target(hdr.bits)
```

`mix(a, b)`:
```
for i in 0..7:
    x = a[i] + b[i]
    x ^= rotl64(x, 13)
    x *= (a[(i+1) & 7] | 1)
    o[i] = rotl64(x, 17) ^ b[(i+4) & 7]
a = o
```

Domain strings, exact lengths (a common source of reimplementation bugs):

| String | Bytes |
|---|---|
| `AETH-DS-v1` | 10 |
| `AETH-SALT` | 9 |
| `AETH-SC-v1` | 10 |
| `AETH-NW-v1` | 10 |
| `AETH-OUT-v1` | 11 |

The header is exactly 84 bytes:
`ver(4) prev(32) merkle(32) ts(4) bits(4) nonce(4) height(4)`, all integers
little-endian.

### Test vectors

Input: `hdr` = 84 zero bytes, `hdr[0] = 1` (ver), `hdr[80] = 1` (height = 1).

**PROD (`DS_KIB = 1048576`):**
```
pow_hash             = 0ddef4705221d4d1776dd9143d7cb12ede2dd506393708b4a4383fb2d6fbc023
BLAKE2b-256(dataset) = 553fd62994750ce9d4c0fe1a352473785b8c2bdda12031a2395130cd1269da9c
Argon2d tag          = 2d96b521102f1e97c7061693a00c6dce388b0856d3564c90c9ff400918a66865
```

**TEST (`DS_KIB = 65536`, 64 MiB):**
```
pow_hash             = dbc03a90944e870b452d53e019dc2f598366686ae142c296c4248916afaa8769
```

The PROD vector is checked on every startup (`run_pow_regression_tests()`).
A mismatch exits with code 1 before a wallet is created.

### Memory and performance

Measured on 16 threads (Windows, MinGW):

```
EPOCH 0  RSS=1030 MiB  cache=1/2      # one epoch cached
EPOCH 1  RSS=2087 MiB  cache=2/2      # two epochs
EPOCH 2  RSS=2088 MiB  cache=2/2
EPOCH 3  RSS=2088 MiB  cache=2/2
Local hashrate: 213–277 H/s
```

- **Steady state:** ~2 GiB (cache holds at most 2 epochs).
- **Peak at an epoch boundary:** 3–4 GiB (cache + new buffer + Argon2d's
  internal arena).
- Exactly one thread builds a given epoch's dataset; the rest wait on a
  `condition_variable`. Readers hold a `shared_ptr`, so an old buffer stays
  alive while it is being read — no race.

**Requirement:** at least 4 GB free RAM, 8 GB comfortable.
PoW profile — press `T`.

---

## Consensus parameters

All values below are committed into the genesis hash (except those marked
*policy*).

### Emission

| Constant | Value |
|---|---|
| `MAX_SUPPLY` | 21,000,000 × 10⁸ = 2,100,000,000,000,000 sat |
| `COIN` | 100,000,000 sat |
| `BLOCK_REWARD` | 50 AETH |
| `HALVING` | 210,000 blocks |
| `MATURITY` | 100 blocks before coinbase can be spent |
| `MIN_FEE` | 10,000 sat (0.0001 AETH) |
| `MINER_FEE_PERCENT` | 20 (after lottery activation) — **not yet committed**, see below |

### Time and difficulty

| Constant | Value |
|---|---|
| `TARGET_BLOCK_TIME` | 600 s |
| `RETARGET_INTERVAL` | 2048 blocks |
| `START_BITS` | `0x1f0a3e00` |
| Retarget clamp | ×4 / ÷4 per epoch |

### Limits

| Constant | Value |
|---|---|
| `MAX_BLOCK_SIZE` | 4 MiB |
| `MAX_TX_SIZE` | 100 KiB |
| `MAX_TX_COUNT` | 10,000 per block |
| `MAX_VOUT` | 4096 per transaction |
| `MAX_TX_PER_SENDER_IN_BLOCK` | 500 |
| `MAX_REORG_DEPTH` | 64 blocks |
| `PROTOCOL_VERSION` | 1 |
| `ADDR_VER` | `0x17` |

### Activations

| Constant | Value | Meaning |
|---|---|---|
| `POS_ACTIVATION_HEIGHT` | 210,000 | fee lottery switches on |
| `GOVERNANCE_START` | 420,000 | voting switches on |
| `VESTING_DEADLINE` | 3,416,400 | one-time forfeit |
| `CODE_IMMUTABLE_BLOCK` | 52,560 | patch freeze (policy) |

### Governance

| Constant | Value |
|---|---|
| `VOTE_WINDOW` | 2016 blocks |
| `GOV_TIMELOCK` | 4320 blocks |
| `GOV_COOLDOWN` | 4320 blocks |
| `GOV_MAX_ACTIVE` | 5 |
| `GOV_QUORUM` | 50% of eligible |
| `GOV_PASS` | 85% of (yes + no) |
| `GOV_SLASH_NO` | 90% → deposit burned |
| `GOV_DEPOSIT` | 100,000 AETH |
| `GOV_MAGIC` | `0xA7E00001` |

### Policy (not consensus, changeable without a fork)

`ORPHAN_MAX_COUNT=128`, `ORPHAN_MAX_BYTES=32 MiB`, `ORPHAN_MAX_CHILDREN=8`,
`ORPHAN_MAX_HEIGHT_DELTA=64`, `MAX_PEERS=125`, `MAX_RB_SIZE=8 MiB`,
`LOC_MAX_HASHES=64`, `RATE_WINDOW_SEC=10`, `MAX_MSGS_PER_WINDOW=1000`,
`MAX_BYTES_PER_WINDOW=8 MiB`, `MAX_TX_PER_WINDOW=100`, `MAX_TX_PER_SENDER=100`,
`MAX_MEMPOOL=10000`, DOIS thresholds.

---

## Difficulty retarget

Recomputed only at heights divisible by `RETARGET_INTERVAL`. All other blocks
inherit the parent's `bits`.

```
prev_h  = next_height - 1
from_h  = max(0, prev_h - RETARGET_INTERVAL)
a_last  = prev_h - mtp_lag(prev_h)
a_first = from_h - mtp_lag(from_h)
span    = a_last - a_first

actual   = MTP(prev_h) - MTP(from_h)
expected = span * TARGET_BLOCK_TIME
actual   = clamp(actual, expected/4, expected*4)

new_target = prev_target * actual / expected      # exact 256-bit arithmetic
new_bits   = target_to_bits(new_target)
```

MTP is the median timestamp of up to 11 trailing blocks.
`mtp_lag(h) = min(h+1, 11) / 2`. With monotonic timestamps the median equals
block `h - lag`, so `actual == expected` leaves `bits` unchanged — the
equilibrium point is stable.

Additional time checks in `connectBlockInternal`:

- `ts > MTP(parent)`;
- `ts > parent.ts` (monotonicity);
- `ts <= now + 2h`;
- at a retarget seam: `ts >= parent.ts - 2h` (time-warp protection).

**Practical consequence.** `START_BITS` is not tuned for 600 s. Early epochs
produce faster blocks; the retarget raises difficulty in steps of at most ×4.
Reaching equilibrium takes several epochs. This is expected behaviour, not a bug.

---

## Genesis and parameter commitment

Genesis contains 2162 outputs. Its `txid` is SHA-256 over the body:

```
"AETHER-GENESIS-V8"
|| LE32(TARGET_BLOCK_TIME) || LE32(RETARGET_INTERVAL) || LE32(START_BITS)
|| LE32(HALVING) || LE32(MATURITY) || LE32(VESTING_MONTHS) || LE32(COOLING_BLOCKS)
|| LE32(POS_ACTIVATION_HEIGHT) || LE32(MAX_BLOCK_SIZE) || LE32(MAX_TX_SIZE)
|| LE32(MAX_TX_COUNT) || LE64(MIN_FEE) || LE64(BLOCK_REWARD) || LE64(MAX_SUPPLY)
|| LE32(EPOCH_SIZE) || LE32(DS_KIB) || LE32(SCRATCH_BYTES) || LE32(WALK)
|| LE32(GOVERNANCE_START) || LE32(VOTE_WINDOW) || LE32(GOV_TIMELOCK)
|| LE32(GOV_COOLDOWN) || LE64(GOV_QUORUM) || LE64(GOV_PASS)
|| LE64(GOV_SLASH_NO) || LE64(GOV_DEPOSIT) || LE32(GOV_MAX_ACTIVE)
|| LE32(PROTOCOL_VERSION) || LE32(MAX_REORG_DEPTH) || LE32(MAX_VOUT)
|| LE32(ADDR_VER) || LE32(VESTING_DEADLINE)
|| LE32(MAX_TX_PER_SENDER_IN_BLOCK) || LE32(GOV_MAGIC)
|| LE32(nout)
|| for each output: LE32(len) || addr || LE64(amt) || LE32(lock)
~~~

`merkle = txid` (a single txid is its own root), `ts = 1748736000`,
`nonce = 314159`, `bits = START_BITS`, `height = 0`.

**Purpose:** changing any committed constant changes the genesis hash. Two
binaries with different rules cannot exchange blocks — `LOC` finds no common
ancestor. This is a real guard against an accidental fork when editing
constants, not just a declaration.

> **Open gap.** `MINER_FEE_PERCENT` is consensus-critical (`pos_coinbase_ok`
> checks `cb.vout_amt[0] != reward + fees * MINER_FEE_PERCENT / 100`) but is
> **not yet in the commitment list**. Add `put_u64(MINER_FEE_PERCENT);` before
> pinning the anchor.

### Pinning the anchor

The constant is currently a placeholder:

```cpp
constexpr const char* EXPECTED_GENESIS_HASH = "PASTE_GENESIS_HASH_HERE";
```

While it is a placeholder the check is **disabled**. To enable it:

1. Confirm every consensus constant is final
   (`MATURITY = 100`, `EPOCH_SIZE = 2048`, `POS_ACTIVATION_HEIGHT = 210000`,
   `TARGET_BLOCK_TIME = 600`).
2. Add `MINER_FEE_PERCENT` to the commitment body.
3. Build, run once, take the `GENESIS HASH: …` line from the output.
4. Paste it in place of the placeholder.
5. Rebuild.
6. Delete `aether_chain/` on **every** node.
7. Distribute one identical binary.

After that, a genesis mismatch produces:

~~~
FATAL: genesis hash mismatch
  expected: <hash>
  got:      <hash>
```

and the process refuses to start.

> **Never pin the anchor while test values are in the code.** A hash taken with
> `EPOCH_SIZE = 4` or `MATURITY = 0` permanently writes those values into the chain.
---

## Economics and emission

```
reward(h) = h / HALVING >= 64 ? 0 : BLOCK_REWARD >> (h / HALVING)
```

| Era | Heights | Reward | Era emission |
|---|---|---|---|
| 0 | 1 – 209,999 | 50 AETH | 10,499,950 |
| 1 | 210,000 – 419,999 | 25 AETH | 5,250,000 |
| 2 | 420,000 – 629,999 | 12.5 AETH | 2,625,000 |
| … | … | … | … |

Genesis premine — **1,260,000 AETH (6%)**:

| Role | Unlocked | Vested | Total |
|---|---|---|---|
| Founder | 50 | 209,950 | 210,000 |
| "Elon" (label) | 0 | 105,000 | 105,000 |
| "Muller" (label) | 0 | 105,000 | 105,000 |
| Ecosystem fund | 840,000 | 0 | 840,000 |
| **Total** | **840,050** | **419,950** | **1,260,000** |

Fees are redistributed, never burned. The only legitimate burn is a governance
deposit slash. This gives a checkable invariant:

```
supply == premine + Σ reward(h), h = 1..height   (minus slashes)
```

Any deviation means coins were lost or created.

> **Note.** Comparing `supply()` against the sum of UTXO amounts does **not**
> catch a lost-input bug: on a bad rollback both quantities drop by the same
> amount and stay equal. Use the emission invariant above.

---

## Vesting and forfeit

Every allocation except the founder's 50 AETH and the ecosystem fund is split
into **720 equal slices**:

```
slice   = total / VESTING_MONTHS
lock(i) = (i + 1) * COOLING_BLOCKS       # COOLING_BLOCKS = 4380
```

4380 blocks ≈ 30.4 days at 600 s. The last slice receives the division
remainder so the sum is exact.

- A slice is spendable only at `height >= lock`.
- **Claim** is a self-send to your own address. The new UTXO has `lock = 0` and
  `h = current height`, which removes it from forfeit scope.
- At `VESTING_DEADLINE = 780 × 4380 = 3,416,400` (≈65 years) every **unclaimed**
  genesis slice with `lock > 0` is reassigned to the ecosystem fund: `addr`
  changes, `lock` clears. Amounts do not change.
- The forfeit is recorded in `b.spent`, so it rolls back correctly on a reorg.

The ecosystem index is computed as `3 × VESTING_MONTHS + 1` rather than
hard-coded, so it stays correct if the slice count changes.

Keys: `V` — vesting status, `K` — claim unlocked slices (batched at 400 UTXO per
transaction to stay under `MAX_TX_SIZE`).

---

## PoW + fee lottery

Mining **does not stop** after the first halving. A second layer activates.

### Before `POS_ACTIVATION_HEIGHT`

```
coinbase: 1 output
  [0] miner ← reward + all fees
```

### After `POS_ACTIVATION_HEIGHT`

The recipient is determined **before** the coinbase is assembled, from the chain:

```
window = min(height, 210000)
fold   = BE64(parent_hash[0..7])
idx    = fold % window
payee  = coinbase_address( block[height - window + idx] )
```

The winner is therefore the miner of one of the last 210,000 blocks. There is
no staking, no coin lock-up and no validator registry.

```
if payee is empty or payee == miner:
    coinbase: 1 output → miner ← reward + fees
else:
    coinbase: 2 outputs
      [0] miner ← reward + fees * MINER_FEE_PERCENT / 100      # 20%
      [1] payee ← fees - miner_cut                             # 80%
```

`pos_coinbase_ok()` checks exact amounts, with no rounding in the miner's
favour. The split exists so the miner keeps an incentive to include
transactions: at 100% giveaway an empty block would be strictly more profitable.

**Known weakness.** The miner of block N can grind the nonce so that `hash(N)`
selects their own address as recipient for N+1. This requires finding many valid
PoW solutions per block, so it is only practical at a large hashrate share.
Commit-reveal / VRF is not implemented.

---

## Governance

Silent until `GOVERNANCE_START = 420,000` (the second halving).

### Changeable parameters

| id | Parameter | Range |
|---|---|---|
| 1 | `P_MAX_BLOCK_SIZE` | 100,000 … 8 MiB |
| 2 | `P_MIN_FEE` | 1 … 100,000,000 sat |
| 3 | `P_MAX_TX_COUNT` | 1 … 10,000 |

`step_ok()` allows at most ×2 / ÷2 relative to the current value. Sharp jumps
are impossible.

### Lifecycle

```
OUT_PROP (deposit exactly GOV_DEPOSIT)
  → proposal open for VOTE_WINDOW blocks
  → OUT_VOTE votes (coins must be born BEFORE start_h)
  → GOV_TIMELOCK after end_h: tally
       passed = yes >= elig*50%  AND  yes >= (yes+no)*85%
       slash  = no  >= elig*90%  → deposit burned
  → if passed, the parameter is written to plog_ and applies from that height
~~~

Voting coins stay on their own address: the output's `kind` becomes `OUT_VOTE`,
the owner does not change. After the tally `kind` returns to `OUT_PAY`.

Every state change is recorded in `GovUndo` and rolled back on a reorg
(`undo_gov`), including proposal numbering and the parameter journal.

Limits: at most 5 active proposals, and a `GOV_COOLDOWN` gap after the previous
window closes.

Key `G` in the wallet menu: list, `P` — propose, `V` — vote.

---

## Transactions and UTXO

### Outpoint key

One generator, used everywhere:

```cpp
outpoint_key(id, idx) = hex_lowercase(id[0..31]) + "_" + decimal(idx)
```

The same format in the chain, mempool, miner and wallet. A hex/dec divergence
was a real bug (indices ≥ 10 did not match) — eliminated.

### Txid

`SHA-256` of the canonical body **without signatures**:
`coinbase_flag [height] || vin(txid,idx) || vout(addr,amt,kind,prop,choice,value) || fee || lock`.

The coinbase additionally commits the height — otherwise an identical reward
would produce an identical txid.

### Merkle

An odd level is padded with the constant `0xA7 00…00`, **not** by duplicating
the last hash. Duplication yields the collision `[a,b,c]` ≡ `[a,b,c,c]`
(CVE-2012-2459).

### Checks in `connectBlockInternal`

- exactly one coinbase, and it is `txs[0]`;
- `txid == canonical_txid`;
- no duplicate txids and no duplicate inputs;
- every input exists, `kind == OUT_PAY`, mature, unlocked;
- signature valid, `pub2addr(pub) == addr` of the input;
- `fee == in_sum - out_sum` **exactly**, and `fee >= param_at(h, P_MIN_FEE)`;
- `lock <= height`;
- block / transaction size, output count and per-sender tx count limits;
- coinbase against the honest fee total;
- `supply + subsidy <= MAX_SUPPLY`.

### Reorg

- depth capped at `MAX_REORG_DEPTH = 64`;
- the common ancestor must be in the chain index, otherwise reject **before**
  any state change;
- rollback restores inputs from `b.spent`, erases outputs, undoes governance;
- `spent` is rebuilt on every load by replaying blocks (`rebuild_utxo`), not
  read from a cache — this closes coin loss on a reorg after restart;
- rolled-back transactions return to the mempool and are revalidated.

---

## Wallet

### Creation

BIP39: 128 or 256 bits of entropy from `CryptGenRandom` / `/dev/urandom` →
12 or 24 words → `PBKDF2-HMAC-SHA512(phrase, "mnemonic", 2048)` → seed →
`SHA-256(seed || "Aether seed v1")` → private key → secp256k1 → HASH160 →
Base58Check with version `0x17` → address `AETH_…`.

Entropy source failure → `abort()`. Silently generating a key from
uninitialised memory is not possible.

### Encryption at rest

`AEW1` format:

~~~
magic(4) ver(1) salt(16) len(4) ciphertext(len) mac(32)
~~~

- KDF: `PBKDF2-HMAC-SHA512(password, salt, 200,000)` → 64 bytes →
  encryption key (32) + MAC key (32);
- cipher: AES-256-CTR on the in-house `encrypt_block`;
- integrity: `HMAC-SHA256(mac_key, salt || ciphertext)`, constant-time compare;
- write: temp file → `MoveFileExA(REPLACE_EXISTING | WRITE_THROUGH)` (Windows)
  / `rename` (POSIX). No window where the file is missing.

Password minimum 8 characters, three attempts on unlock. The password is never
stored — only derived keys live in memory for the session.

### Recovery

Seed phrase → the same private key → the same address. A new password is set.

> **The password protects the file. The seed phrase protects the money.**
> Lost the password but have the phrase — restore. Lost the phrase — no.
> Write the phrase on paper. A screen, chat, screenshot or log is not storage.

---

## P2P protocol

Custom, over TCP. Default port **31415**; if busy, `base … base+16` is scanned.

| Prefix | Format | Purpose |
|---|---|---|
| `HI` | `'H','I' + cookie(8)` | preface, clears embryonic status |
| `CHAIN` | `'C','H','A','I','N' + height(4)` | announce own height |
| `LOC` | `'L','O','C' + count(4) + count×32` | locator: peer cursor + sparse list down to genesis |
| `REQBLK` | `'R','E','Q','B','L','K' + from(4)` | request blocks from a height |
| `BL` | `'B','L' + size(4) + block` | block |
| `TX` | `'T','X' + size(4) + tx` | transaction |
| `ADDR` | `'A','D','D','R' + port(2) + count(2) + entries` | address exchange |
| `GADDR` | `'G','A','D','D','R'` | request addresses |

### Sync

1. Exchange `HI`, then `CHAIN` and `LOC`.
2. The receiver finds the first known hash → common ancestor.
3. No common ancestor → the connection is closed (foreign chain).
4. Peer ahead → `send_blocks(common+1)`; behind → `REQBLK`.
5. A block with an unknown parent goes to the orphan map, the peer cursor is
   updated, and `REQBLK` is sent for `height-128`.

### Limits

| Item | Value |
|---|---|
| `REQBLK` reply | ≤ 32 blocks and ≤ 8 MiB |
| Receive buffer per peer | 8 MiB, overflow → disconnect |
| Messages / 10 s | 1000 |
| Bytes / 10 s | 8 MiB |
| TX / 10 s per peer | 100 |
| `LOC` | at most 1/s per peer |
| `REQBLK` | at most 1 per 2 s per peer |
| `ADDR` per message | ≤ 32 |
| Locator | ≤ 64 hashes |
| Silence timeout | 300 s |

### Peer discovery

`addrbook_` up to 128 entries, at most 2 per /16 subnet, 7-day TTL, split into
`tried` / `new`. Persisted to `peers.dat`. Seed addresses are never gossiped.
Loopback is exempt from bans.

---

## Observers: DOIS / Aegis / AntiAbuse

**None of them are part of consensus.** Their return value never affects block
acceptance. Only objective rules enter consensus.

### DOIS

Miner observer: trust / survival scores, ASIC suspicion from declared memory,
a 1008-block window, natural selection of inactive entries. Plus an evolutionary
journal (`DOIS`): health, "sickness", patch "reproduction" — deterministic from
the block hash, for observation and graphs.

The "founder" flag is a journal entry, **not a privilege**: all checks run as
for any other miner.

### Aegis

IP karma: `GARBAGE / FLOOD / BAD_POW / JUNK / HUGE` lower it, time restores it.
Thresholds → shadow or a temporary ban. Persisted to `aegis.dat`.

### AegisShield

Socket layer: embryonic slots with a 3-second preface timeout, per-/24 and
per-/16 caps, token bucket, adaptive pressure. Never calls `pow_ok` and never
touches the chain.

### AntiAbuse

Scoring in **shadow mode**: it computes what it would do, but does not ban.
This allows comparing its rules against Aegis on live traffic before enabling
it. Keys `T` — stats, `Y` — shadow log.

---

## Decoupling and Constitution

**Decoupling** — a counter of permitted code changes: until
`CODE_IMMUTABLE_BLOCK` (52,560 ≈ 1 year) at most `MAX_PATCHES = 18` patches are
allowed; after that the state is `FROZEN`. Key `D`.

**Constitution v8.0** — 13 articles printed by key `C`: emission, halving,
vesting, DOIS, decoupling, governance, PoS after halving, founder immunity,
no censorship, ecosystem fund, unclaimed → ecofund, patch cooldown, the
Constitution itself.

This is a declaration of intent in code, not an enforcement mechanism. Articles
backed by consensus are marked `[X]`.

---

## Build

### Requirements

- A C++17 compiler with `unsigned __int128` (GCC / Clang, 64-bit).
  **MSVC will not work** — no `__int128`.
- At least 4 GB free RAM, 8 GB comfortable.
- ~2 GB of disk for the chain (grows linearly).

### Windows (MinGW / TDM-GCC) — verified

```bash
g++ -std=c++17 -O2 -pthread Aether/aether.cpp -o Aether.exe ^
    -lws2_32 -ladvapi32 -luser32 -lkernel32 -lpsapi ^
    -static-libgcc -static-libstdc++
```

| Flag | Why |
|---|---|
| `-lws2_32` | sockets |
| `-ladvapi32` | `CryptGenRandom` |
| `-luser32` | clipboard, `GetKeyState` |
| `-lpsapi` | `GetProcessMemoryInfo` (RSS diagnostics) |
| `-static-libgcc -static-libstdc++` | one exe, no third-party DLLs alongside |

`#pragma comment(lib, "psapi.lib")` works only in MSVC. MinGW ignores it, so
`-lpsapi` must be explicit, otherwise:
`undefined reference to GetProcessMemoryInfo`.

Alternative without `-lpsapi`: call `K32GetProcessMemoryInfo` instead
(exported by kernel32).

**Dev-C++ / Embarcadero:** `Project → Project Options → Parameters → Linker`,
add `-lpsapi` after `-lkernel32`. Then **Rebuild All**, not Compile — otherwise
the Makefile is not regenerated.

Do not add `-flto` on TDM-GCC 9.x: `lto-wrapper` failures are common on a single
large translation unit.

### Linux / macOS — not ready

POSIX branches already exist for the filesystem, entropy, password input,
atomic writes and RSS. **But the following remain outside `#ifdef _WIN32`:**

- crash logger (`EXCEPTION_POINTERS`, `CaptureStackBackTrace`,
  `SetUnhandledExceptionFilter`);
- `diag::` (`TerminateProcess`);
- console (`ReadConsoleInputA`, `GetConsoleMode`, `OpenClipboard`, `GetKeyState`);
- P2P (`closesocket`, `ioctlsocket`, `WSAGetLastError`, `SD_BOTH`, `u_long`);
- `system("cls")`;
- `#ifdef WIN32` instead of `_WIN32` in two places.

The port needs a platform layer (~600–900 lines). See the roadmap.

---

## First run

~~~
Aether.exe [port]
```

Sequence:

1. **PoW regression.** Builds the epoch-0 dataset (~1 GiB, a few seconds) and
   checks the vector. `FAIL` → exit.
2. **Language.** `1` — RU, `2` — EN.
3. **Wallet.** No `wallet.key` → creation: password twice, then the seed phrase
   is shown. Encrypted file → password prompt. An old plaintext wallet →
   an offer to encrypt it.
4. **Chain.** Load `blocks.dat`, replay UTXO and `spent`, verify genesis.
   No chain → create genesis and print `GENESIS HASH`.
5. **P2P + mining.** Bind the port, dial seeds, start
   `hardware_concurrency()` mining threads.

On the very first run you will see:

```
GENESIS HASH: <64 hex>
Outputs: 2162
Paste this into EXPECTED_GENESIS_HASH and rebuild.
```

This is expected. See [Genesis and parameter commitment](#genesis-and-parameter-commitment).

---

## Data files

All paths are relative; `aether_chain/` is created in the process working
directory.

| File | Contents | Rebuilt from |
|---|---|---|
| `blocks.dat` | all blocks (header + transactions) | — source of truth |
| `utxos.dat` | UTXO set cache | replay of `blocks.dat` |
| `gov.dat` | proposals, parameter journal, undo | replay of `blocks.dat` |
| `wallet.key` | private key, `AEW1` encrypted | seed phrase |
| `wallet.mnemonic` | seed phrase, `AEW1` encrypted | paper |
| `peers.dat` | addrbook | seeds + `ADDR` |
| `aegis.dat` | IP karma | — |
| `dois.dat` | evolutionary journal | — |
| `tx_history.dat` | local wallet history | — |
| `own_txids.dat` | own txids (so change is not shown as incoming) | — |
| `backup.dat`, `backup_utxos.dat` | copies after each block | — |
| `aether_crash.log`, `aether_crash.txt` | crash diagnostics | — |

**Important.** `utxos.dat` and `gov.dat` are caches. State is always rebuilt by
replaying blocks on load, so a mismatch between files after an unclean shutdown
does not produce incorrect state.

**Two executables in one working directory will share `aether_chain/`.** Keep
each instance in its own folder.

---

## Console keys

### Main menu

| Key | Action |
|---|---|
| `Q` | quit |
| `W` | enter wallet |
| `B` | balance |
| `M` / `S` / `V` / `N` / `R` | mining stats |
| `O` | DOIS + local hashrate |
| `G` | Aegis |
| `X` | active bans |
| `D` | decoupling |
| `C` | Constitution |
| `P` | peer count |
| `E` | DOIS evolutionary journal |
| `T` | AntiAbuse + PoW profile |
| `Y` | AntiAbuse shadow log |
| `H` | help |

### Wallet menu

| Key | Action |
|---|---|
| `A` | address |
| `B` | balance |
| `S` | send |
| `V` | vesting status |
| `K` | claim unlocked slices |
| `I` | history |
| `G` | governance (voting) |
| `C` | change / restore wallet |
| `M` | show seed phrase |
| `Z` | exit wallet |
| `H` | help |

Address and amount input supports `Ctrl+V`; a paste longer than 128 characters
is rejected.
---

## Two-node test network

Each instance in its own folder, **the same binary** in both.

```
C:\aether\A\Aether.exe
C:\aether\B\Aether.exe
```

Window 1:
```
cd /d C:\aether\A
Aether.exe 31415
```

Window 2:
```
cd /d C:\aether\B
Aether.exe 31416
```

Seeds `127.0.0.1:31415…31422` are already in the code; the nodes find each
other. Key `P` shows the peer count, `M` shows the height.

Expected in the log:
```
🔗 Connected to 127.0.0.1:31415
📤 LOC sent (9 hashes, cursor=no)
📦 Accepted Block #N txs=1
```

If you see `⚠️ LOC: no common ancestor, closing`, the nodes have different
genesis blocks. Causes: different constants in the two binaries, or one
executable picked up the other's data directory.

---

## Verification protocol

Manual and reproducible. There is no automated suite yet.

### T1 — PoW vector

Startup must print `[PoW REGRESSION] PROD vector: OK`.
Checks Argon2d + BLAKE2b + the walk against an independent implementation.

### T2 — Epoch transitions

Temporarily set `EPOCH_SIZE = 4`, run with the full thread count. Watch `RSS`
and `cache`:

```
EPOCH n  RSS=…  cache=2/2  building=no
```

Expected: a sawtooth 2 → 3–4 → 2 GiB, no monotonic growth, no
`BUG: cache > 2`.
**After the test, restore `EPOCH_SIZE = 2048` and wipe the chain** — the value
is committed into the genesis hash.

### T3 — Sync

Two nodes, identical genesis. Same height, `P >= 1`, blocks flow both ways.

### T4 — Transfer

`W → S`, wait for a block with `txs=2`, check the recipient's balance.

### T5 — Restart + reorg (the important one)

Verifies that spent inputs are restored after a restart.

1. Node A alone: mine until coins mature, send a transfer, wait for a block
   with `txs=2`. Record height, txid, balance.
2. Stop A. Copy `aether_chain/` → `snap_common`.
3. Node B, starting from the common snapshot, mines a **heavier** branch
   without the transfer (4+ blocks higher).
4. Start A again. The log must contain:
```
[DIAG] blocks=… need_spent=N have_spent=N     (N > 0, numbers equal)
   → trying reorg to height …
   ✅ Reorg success to #…
```
5. Check the emission invariant:
```
supply == premine + Σ reward(h)
```
   The sender's balance must be restored.

`have_spent = 0` while `need_spent > 0` means inputs are not being restored and
coins burn on rollback. That is a failed test.

### T6 — Input conflict

Create a UTXO with index ≥ 10, then send two transactions spending it. The
second must be rejected by the mempool, and the wallet must not select the
already-busy UTXO (`spent_keys()`).

### T7 — Unclean shutdown

Kill the process during `save()`. Restart. State must match a replay of the
blocks — the `utxos.dat` / `gov.dat` caches must not affect the result.

---

## Verified by running

- **PoW vector** — matches an independent implementation (Python +
  `argon2-cffi`), 5 separate checks.
- **Genesis** — 2162 outputs, totals match the expected allocation.
- **Mining** — 16 threads, 213–277 H/s, blocks accepted.
- **Epoch transitions** — `cache=2/2`, RSS stable at ~2088 MiB, no OOM and no
  growth across transitions; construction is serialised.
- **P2P** — connect, `LOC`, `REQBLK`, sync, IBD, orphan map.
- **Reorg** — rollback and connection of a heavier branch.
- **Wallet** — creation, encryption, unlock, restore from phrase, transaction
  construction and signing.
- **Transfer** — inclusion in a block, credit to the recipient.
- **Save/load** — atomic writes, replay on load.

### Implemented but never exercised at real heights

- **Fee lottery** (`POS_ACTIVATION_HEIGHT = 210,000`) — the code exists and the
  20/80 split is enforced in consensus, but the chain has not reached that height.
- **Governance** (`GOVERNANCE_START = 420,000`) — proposals, votes, quorum,
  timelock, slashing and undo are written but have never executed.
- **Vesting forfeit** (`VESTING_DEADLINE = 3,416,400`) — the mechanism exists;
  the height is unreachable in tests.
- **Vesting unlock** — the first slice opens at block 4380.

Treat these paths as unverified until they are tested separately with
temporarily lowered activation heights (and the values restored before pinning
the anchor).

---

## Known limitations

An honest list. It should shrink, not disappear.

### Launch blockers

| Item | State |
|---|---|
| `EXPECTED_GENESIS_HASH` | placeholder → the check is disabled. Divergent constants pass silently |
| `MINER_FEE_PERCENT` | consensus-critical, but not yet in the genesis commitment |
| Linux/macOS build | does not compile: Windows code outside `#ifdef` |
| Public seed | commented out, no VPS yet |

### Architecture

| Item | Consequence |
|---|---|
| Chain and UTXO entirely in RAM | scaling unverified beyond a few thousand blocks; needs mmap/DB |
| UTXO key is a ~70-byte string | memory overhead at millions of outputs |
| `utxo2 = utxo_` copy per block | linear cost to connect a block |
| No checkpoints | a theoretical reorg from genesis given enough work |

### Cryptography

| Item | Consequence |
|---|---|
| `pt_mul` is double-and-add | timing depends on key bits → timing side-channel |
| `mul_mod_n` uses 256 additions | signing/verification several times slower than necessary |
| Signatures are not canonical DER | incompatible with external wallets (deliberate) |
| No external audit | hand-written crypto has not been reviewed by a third party |

### Economics

| Item | Consequence |
|---|---|
| Lottery derived from `parent_hash` | a miner with a large hashrate share can influence selection by grinding |
| 6% premine | not a fair launch; stated openly |
| 60-year vesting | not a venture norm; a deliberate decision |

### Process

| Item | Consequence |
|---|---|
| One developer | bus factor = 1, no peer review |
| Manual tests | no CI, no regression suite beyond the PoW vector |
| `tx_history_` without a mutex | `on_drop` is called from P2P/miner threads — data race |

---

## Threat model

| Threat | Defence | Status |
|---|---|---|
| Wallet file theft | AES-256-CTR + HMAC, PBKDF2 200k | implemented |
| Password loss | recovery from the BIP39 phrase | implemented |
| Key generation from garbage | `abort()` on entropy failure | implemented |
| Block forgery | PoW + merkle + canonical txid + signatures | implemented |
| Double spend inside a block | input checks, `seen_vin`, mempool conflict detection | implemented |
| Merkle collision | constant padding instead of duplication | implemented |
| Time warp | MTP + monotonicity + retarget seam check | implemented |
| Deep reorg | `MAX_REORG_DEPTH = 64` | implemented |
| Flood / oversized messages | rate limits, 8 MiB buffer, block/tx caps | implemented |
| Eclipse | /16 buckets, addrbook, tried/new split | partial |
| Orphan flood | 128 blocks / 32 MiB / 8 children | implemented |
| Coin loss on rollback after restart | `spent` replay on load | implemented |
| Timing attack on ECDSA | — | **not defended** |
| Lottery grinding | — | **not defended** |
| ASIC / GPU farms | 1 GiB memory-hard | slows, does not block |
| Local `blocks.dat` substitution | genesis check (once the anchor is pinned) | partial |

---

## Roadmap

Ordered by dependency, not by appeal.

### Before the first public network

1. Commit `MINER_FEE_PERCENT` into the genesis body.
2. Mutex on `tx_history_` (`on_drop` runs on worker threads).
3. Pin `EXPECTED_GENESIS_HASH`, wipe data on every node.
4. Run T5 (restart + reorg with a transfer) until `gap = 0`.
5. Test with lowered activation heights: lottery, governance, forfeit.

### Infrastructure

6. Platform layer: sockets, console, crash handler → Linux build.
7. Public seed on a VPS (Linux is cheaper and does not reboot for updates).
8. CI: build + PoW vector on every push.

### Scaling

9. Blocks and UTXO on disk (mmap / LMDB), LRU cache in memory.
10. Incremental `eligible` accounting in governance instead of a full scan.
11. Remove the double allocation in Argon2d (arena directly in the buffer) —
    one GiB less peak.

### Security

12. Constant-time `pt_mul` (Montgomery ladder) + a 200-scalar test.
13. `mul_mod_n` via schoolbook multiplication + reduction mod N, with vectors.
14. External review of the cryptographic primitives.
15. Commit-reveal / VRF for the lottery.

### Hygiene

16. Remove dead code: `gen_wallet_bip39`, `MIN_STAKE`, `POS_TRANSITION_BLOCK`,
    `undo_`, `spent_`, `hex32`, `findAnywhere`, `wallet_new`, `wallet_restore`,
    the old `Peer` + `NetMessage`, `namespace rx`, the `CHECK` macro.
17. A single `wallet.dat` instead of the `wallet.key` + `wallet.mnemonic` pair.
18. Split the file into modules — or at least into clearly bounded sections.

---

## Repository layout

```
AETHER/
├── Aether/
│   └── aether.cpp      # the whole node: crypto, consensus, P2P, wallet, miner
├── README.md           # this file (English)
├── README.ru.md        # Russian version
├── LICENSE             # MIT
└── NOTICE              # BIP39 wordlist attribution
```

One file is a deliberate decision: the audit surface equals one file, there are
no dependencies, and the build is one command. The cost is navigation and the
entry barrier for contributors. The trade-off is accepted openly.

---

## Credits and licenses

AETHER uses the following public works. All are listed in full.

### Consensus and structure

- **Bitcoin whitepaper** (Satoshi Nakamoto, 2008) — UTXO model, nBits,
  halving, chain work, sync structure, orphan handling.
- **Peercoin** (Sunny King, 2012) — the proof-of-stake concept.
- **MTP** (John Tromp, 2016) — large-memory PoW concept.
- **BIP66** — strictness of signature encoding (the idea, not the code).

### Cryptography

- **RFC 9106** — Argon2 (Biryukov, Dinu, Khovratovich).
- **RFC 7693** — BLAKE2 (Aumasson, Neves, Wilcox-O'Hearn, Winnerlein).
- **FIPS 180-4** — SHA-256 / SHA-512.
- **FIPS 197** — AES.
- **SEC 2** — the secp256k1 curve.
- **RFC 6979** — deterministic ECDSA `k`.
- **RFC 8018** — PBKDF2.
- **RIPEMD-160** (Dobbertin, Bosselaers, Preneel).
- **BIP39** (Palatinus, Rusnak, Voisine, Bowe, 2013) — mnemonic format and the
  English 2048-word list.

### What exactly is borrowed

- **The BIP39 English wordlist** — included verbatim, MIT licensed.
  Attribution in `NOTICE`.
- **Everything else** — specifications and whitepapers, not source code.
  Algorithms are used, not reference implementations. Not a single line from
  those projects is in AETHER.

### License

**MIT.** See `LICENSE`.

The code is open. Read it, compare it, judge for yourself.

---

## Feedback

Found a bug in consensus, cryptography or economics — open an issue with a
minimal reproduction: version/constants, steps, expected and actual behaviour,
log.

Especially valuable:

- `supply` diverging from the emission invariant;
- `have_spent = 0` while `need_spent > 0` after a restart;
- a PoW vector mismatch on another platform;
- a reorg that loses or creates coins;
- any hash difference between two nodes with identical genesis.

Pull requests: one change per commit, with a note on whether it breaks
consensus. Changes to committed constants require re-pinning the anchor and
wipe the chain — say so explicitly.

---

## Why this exists

Not for a market cycle. Not for a treasury. Not for a team.

For the belief that what is publicly available should stay available — a coin,
a ledger, a way to hold what is yours — to people without lawyers, without
funds, without an organisation behind them.

This was written alone, in spare hours. It is not finished.
But it is honest about what it is and what it is not.

*Believe and participate.*

# AETHER

Блокчейн на proof-of-work, написанный с нуля на C++17. Один человек, один файл,
ноль внешних криптографических библиотек.

**Язык:** Русский · [English](README.en.md)

> **English abstract.** AETHER is a from-scratch UTXO blockchain in a single C++17
> translation unit. Memory-hard PoW (Argon2d, 1 GiB dataset, 65 536-step walk),
> own P2P protocol, own secp256k1/BIP39/BLAKE2b/RIPEMD-160/AES implementations,
> 21 M cap, 60-year vesting, on-chain governance, and a fee-lottery layer that
> activates alongside PoW after the first halving. Research / pre-release.
> **Not ready for real funds.** No external audit.

---

## ⚠️ Статус

**Исследовательский / до-релиз.** Консенсус работает, ноды синхронизируются,
блоки находятся. Но:

- внешнего аудита не было;
- якорь генезиса не зафиксирован (`EXPECTED_GENESIS_HASH` — заглушка);
- сборка проверена только под Windows/MinGW;
- вся цепь и UTXO живут в оперативной памяти;
- ECDSA не constant-time.

**Не используйте для реальных средств.** Полный список — в разделах
[«Что проверено»](#что-проверено-запуском) и
[«Известные ограничения»](#известные-ограничения).

---

## Содержание

1. [Что это](#что-это)
2. [Чем это не является](#чем-это-не-является)
3. [Оговорка об именах](#оговорка-об-именах)
4. [Архитектура](#архитектура)
5. [Криптография](#криптография)
6. [Proof-of-Work: aeth_pow v1](#proof-of-work-aeth_pow-v1)
7. [Параметры консенсуса](#параметры-консенсуса)
8. [Ретаргет сложности](#ретаргет-сложности)
9. [Генезис и привязка параметров](#генезис-и-привязка-параметров)
10. [Экономика и эмиссия](#экономика-и-эмиссия)
11. [Вестинг и форфейт](#вестинг-и-форфейт)
12. [PoW + лотерея комиссий](#pow--лотерея-комиссий)
13. [Управление (governance)](#управление-governance)
14. [Транзакции и UTXO](#транзакции-и-utxo)
15. [Кошелёк](#кошелёк)
16. [P2P-протокол](#p2p-протокол)
17. [Наблюдатели: DOIS / Aegis / AntiAbuse](#наблюдатели-dois--aegis--antiabuse)
18. [Декаплинг и Конституция](#декаплинг-и-конституция)
19. [Сборка](#сборка)
20. [Первый запуск](#первый-запуск)
21. [Файлы данных](#файлы-данных)
22. [Клавиши консоли](#клавиши-консоли)
23. [Тестовая сеть из двух нод](#тестовая-сеть-из-двух-нод)
24. [Протокол проверки](#протокол-проверки)
25. [Что проверено запуском](#что-проверено-запуском)
26. [Известные ограничения](#известные-ограничения)
27. [Модель угроз](#модель-угроз)
28. [Дорожная карта](#дорожная-карта)
29. [Структура репозитория](#структура-репозитория)
30. [Благодарности и лицензии](#благодарности-и-лицензии)
31. [Обратная связь](#обратная-связь)
32. [Зачем это существует](#зачем-это-существует)

---

## Что это

AETHER — независимая реализация UTXO-блокчейна. Не форк Bitcoin Core, не форк
чего-либо ещё. Используются публичные криптографические спецификации и публичные
концепции консенсуса, собранные в собственную конструкцию.

Отличительные решения:

- **Memory-hard PoW.** Argon2d (RFC 9106) строит dataset 1 ГиБ на эпоху;
  каждый хеш проходит 65 536 шагов случайного блуждания по dataset и
  2 МиБ скретчпаду. Параметры выбраны под домашний CPU, не под ферму.
- **Собственный P2P.** `HI` / `CHAIN` / `LOC` / `REQBLK` / `BL` / `TX` /
  `ADDR` / `GADDR`. Не `inv` / `getdata` / `headers`.
- **Симбиоз PoW и лотереи комиссий.** После первого халвинга майнинг не
  прекращается. Добавляется второй слой: 80% комиссий блока уходит случайно
  выбранному майнеру исторического блока, 20% остаётся тому, кто нашёл блок.
- **Вестинг на 60 лет.** 720 месячные доли, явное востребование самопереводом,
  одноразовый форфейт невостребованного в эко-фонд.
- **On-chain управление** параметрами блока и комиссии, с депозитом, кворумом,
  таймлоком и откатом при реорге.
- **Ноль внешних зависимостей в консенсусном пути.** SHA-256, SHA-512,
  BLAKE2b, AES-256, Argon2d, RIPEMD-160, secp256k1, BIP39, HMAC, PBKDF2 —
  всё в этом файле.

Слоган: **«Веруй и участвуй» / «Believe and Participate»**.

---

## Чем это не является

- **Не форк.** Bitcoin Core, Bitweb, RinCoin, NKL и любые другие репозитории
  не копировались. Ни одного файла.
- **Не конкурент Bitcoin.** Другая точка в пространстве решений.
- **Не заявление, что memory-hard PoW блокирует GPU.** Argon2d с 1 ГиБ
  существенно замедляет GPU, но не делает их невозможными. Полностью
  блокирует GPU только 8+ ГиБ на поток — это убивает домашние машины.
  Компромисс обсуждается открыто, не скрывается.
- **Не новый класс консенсуса.** Memory-hard PoW на UTXO уже существует.
  Это реализация известной конструкции одним человеком.
- **Не инвестиционный продукт.** Нет токеномики для продажи, нет роадмапа
  листингов, нет обещаний доходности.

---

## Оговорка об именах

В генезис-распределении есть адреса с метками `Elon` и `Bernhard Muller`.

**Это вымышленные метки.** Они не обозначают реальных людей, партнёрства,
аффилированности, одобрения или финансового участия. Любое совпадение с
реальными лицами непреднамеренно и не является заявлением о связи.

Метки — заполнители для ролей распределения, выбранные по личным причинам
на момент написания. Не следует читать в них ничего большего.

---

## Архитектура

Один трансляционный单元, ~15 000 строк, порядок слоёв снизу вверх:

```
платформа (fs, getch, termios/select)
  ↓
криптопримитивы
  sha512 → bip39 → sha256 → blake2b → aes → argon2 → ripemd160 → base58 → ecdsa
  ↓
PoW                          aeth_pow: dataset-кэш, scratch, walk
  ↓
сложность                    U256, bits_to_target, retarget_bits, MTP
  ↓
структуры                    Transaction, BlockHeader, Block, UTXO, merkle_root
  ↓
кошелёк                      walletcrypt (AES-CTR+HMAC), Wallet (BIP39)
  ↓
цепь                         Blockchain: connect / rollback / reorg / rebuild
  ↓
наблюдатели                  DOIS, DOISManager, FairBanSystem, Decoupling
  ↓
мемпул                       Mempool: fee-rate ordering, conflict, revalidate
  ↓
сеть                         Aegis, AegisShield, AntiAbuse, P2P
  ↓
майнер                       Miner: N потоков, nonce-диапазоны
  ↓
приложение                   AetherNode: консоль, кошелёк, история
```

Ключевые инварианты:

- `pow_ok()` — единственное место, где проверяется PoW.
- `connectBlockInternal()` — единственное место, где блок становится частью цепи.
- `next_work_required_unlocked()` — единственное место, где вычисляется сложность.
- `outpoint_key()` — единственное место, где формируется ключ UTXO.
- DOIS / Aegis / AntiAbuse **никогда** не отвергают блок.

---

## Криптография

Все примитивы реализованы по опубликованным спецификациям. Референсный код
не копировался.

| Примитив | Назначение | Стандарт |
|---|---|---|
| SHA-256 | txid, merkle, block hash, адреса | FIPS 180-4 |
| SHA-512 | HMAC для PBKDF2 (BIP39, шифрование кошелька) | FIPS 180-4 |
| BLAKE2b | dataset seed/salt, скретчпад, финальный хеш PoW | RFC 7693 |
| AES-256 | шифрование кошелька (CTR) | FIPS 197 |
| Argon2d | построение dataset PoW | RFC 9106, v0x13 |
| RIPEMD-160 | HASH160 для адреса | ISO/IEC 10118-3 |
| secp256k1 | ECDSA подписи транзакций | SEC 2 |
| RFC 6979 | детерминированный `k`, low-S нормализация | RFC 6979 |
| BIP39 | мнемоника 12/24 слова → seed | BIP39 |
| PBKDF2-HMAC-SHA512 | seed из фразы (2048), ключ из пароля (200 000) | RFC 8018 |
| Base58Check | адрес `AETH_…`, версия `0x17` | Bitcoin Base58 |

AES S-box не захардкожен: генерируется обращением в GF(2⁸) с аффинным
преобразованием при первом использовании.

**Что проверено численно:** `pow_hash` совпал с независимой реализацией на
Python + `argon2-cffi` (см. [векторы](#тестовые-векторы)). Это подтверждает
корректность Argon2d, BLAKE2b и обхода одновременно.

**Что не проверено:** ECDSA-подписи не сверялись с внешней библиотекой
вектор-в-вектор. Формат подписи собственный (фиксированные 70 байт, порядок
limb'ов обратный каноническому secp256k1) — совместимости с внешними
кошельками нет и не заявляется.

---

## Proof-of-Work: aeth_pow v1

### Параметры

| Параметр | Значение |
|---|---|
| `EPOCH_SIZE` | 2048 блоков |
| `DS_KIB` | 1 048 576 KiB = **1 ГиБ** dataset |
| `SCRATCH_BYTES` | 2 МиБ скретчпад на хеш |
| `WALK` | 65 536 шагов блуждания |
| Argon2d | `p=1`, `t=1`, `m=DS_KIB`, `tagLen=32`, `v=0x13` |

### Алгоритм

```
height = LE32(hdr[80..83])
epoch  = height / EPOCH_SIZE

seed   = BLAKE2b-256("AETH-DS-v1" || LE32(epoch))
salt   = BLAKE2b-256("AETH-SALT" || seed)[0..15]
dataset= Argon2d(P=seed, S=salt, p=1, t=1, m=DS_KIB, tagLen=32)   # 1 ГиБ, кэш на эпоху

# скретчпад: 32 768 блоков по 64 байта
for i in 0 .. SCRATCH_BYTES/64 - 1:
    scratch[i] = BLAKE2b-512("AETH-SC-v1" || hdr || LE32(i))

state = BLAKE2b-512("AETH-NW-v1" || hdr)

repeat WALK times:
    a  = LE64x8(state)
    iD = a[0] & (nD - 1)                  # nD = dataset_bytes / 64
    mix(a, LE64x8(dataset[iD]))
    iS = a[1] & (nS - 1)                  # nS = SCRATCH_BYTES / 64
    mix(a, LE64x8(scratch[iS]))
    scratch[iS] = LE64x8(a)
    state       = scratch[iS]

result = BLAKE2b-256("AETH-OUT-v1" || state || hdr)
accept if BE256(result) <= bits_to_target(hdr.bits)
```

`mix(a, b)`:
```
for i in 0..7:
    x = a[i] + b[i]
    x ^= rotl64(x, 13)
    x *= (a[(i+1) & 7] | 1)
    o[i] = rotl64(x, 17) ^ b[(i+4) & 7]
a = o
```

Доменные строки, точные длины (частая ошибка при повторной реализации):

| Строка | Байт |
|---|---|
| `AETH-DS-v1` | 10 |
| `AETH-SALT` | 9 |
| `AETH-SC-v1` | 10 |
| `AETH-NW-v1` | 10 |
| `AETH-OUT-v1` | 11 |

Заголовок — ровно 84 байта: `ver(4) prev(32) merkle(32) ts(4) bits(4) nonce(4) height(4)`,
все целые little-endian.

### Тестовые векторы

Вход: `hdr` = 84 нулевых байта, `hdr[0] = 1` (ver), `hdr[80] = 1` (height = 1).

**PROD (`DS_KIB = 1048576`):**
```
pow_hash            = 0ddef4705221d4d1776dd9143d7cb12ede2dd506393708b4a4383fb2d6fbc023
BLAKE2b-256(dataset)= 553fd62994750ce9d4c0fe1a352473785b8c2bdda12031a2395130cd1269da9c
Argon2d tag         = 2d96b521102f1e97c7061693a00c6dce388b0856d3564c90c9ff400918a66865
```

**TEST (`DS_KIB = 65536`, 64 МиБ):**
```
pow_hash            = dbc03a90944e870b452d53e019dc2f598366686ae142c296c4248916afaa8769
```

Вектор PROD проверяется при каждом старте (`run_pow_regression_tests()`).
Несовпадение → выход с кодом 1 до создания кошелька.

### Память и производительность

Замеры на 16 потоках (Windows, MinGW):

```
EPOCH 0  RSS=1030 MiB  cache=1/2      # одна эпоха в кэше
EPOCH 1  RSS=2087 MiB  cache=2/2      # две эпохи
EPOCH 2  RSS=2088 MiB  cache=2/2
EPOCH 3  RSS=2088 MiB  cache=2/2
Local hashrate: 213–277 H/s
```

- **Steady state:** ~2 ГиБ (кэш держит максимум 2 эпохи).
- **Пик на границе эпохи:** 3–4 ГиБ (кэш + новый буфер + арена внутри Argon2d).
- Dataset одной эпохи строит **один** поток; остальные ждут на
  `condition_variable`. Читатели держат `shared_ptr`, поэтому старый буфер
  жив, пока его читают — гонки нет.

**Требование:** минимум 4 ГБ свободной RAM, комфортно 8 ГБ.
Профиль PoW — клавиша `T`.

---

## Параметры консенсуса

Все значения ниже входят в хеш генезиса (кроме отмеченных как policy).

### Эмиссия

| Константа | Значение |
|---|---|
| `MAX_SUPPLY` | 21 000 000 × 10⁸ = 2 100 000 000 000 000 sat |
| `COIN` | 100 000 000 sat |
| `BLOCK_REWARD` | 50 AETH |
| `HALVING` | 210 000 блоков |
| `MATURITY` | 100 блоков до траты coinbase |
| `MIN_FEE` | 10 000 sat (0.0001 AETH) |
| `MINER_FEE_PERCENT` | 20 (после активации лотереи) |

### Время и сложность

| Константа | Значение |
|---|---|
| `TARGET_BLOCK_TIME` | 600 с |
| `RETARGET_INTERVAL` | 2048 блоков |
| `START_BITS` | `0x1f0a3e00` |
| Кламп ретаргета | ×4 / ÷4 за эпоху |

### Лимиты

| Константа | Значение |
|---|---|
| `MAX_BLOCK_SIZE` | 4 МиБ |
| `MAX_TX_SIZE` | 100 КиБ |
| `MAX_TX_COUNT` | 10 000 на блок |
| `MAX_VOUT` | 4096 на транзакцию |
| `MAX_TX_PER_SENDER_IN_BLOCK` | 500 |
| `MAX_REORG_DEPTH` | 64 блока |
| `PROTOCOL_VERSION` | 1 |
| `ADDR_VER` | `0x17` |

### Активации

| Константа | Значение | Смысл |
|---|---|---|
| `POS_ACTIVATION_HEIGHT` | 210 000 | включение лотереи комиссий |
| `GOVERNANCE_START` | 420 000 | включение голосования |
| `VESTING_DEADLINE` | 3 416 400 | одноразовый форфейт |
| `CODE_IMMUTABLE_BLOCK` | 52 560 | заморозка патчей (policy) |

### Управление

| Константа | Значение |
|---|---|
| `VOTE_WINDOW` | 2016 блоков |
| `GOV_TIMELOCK` | 4320 блоков |
| `GOV_COOLDOWN` | 4320 блоков |
| `GOV_MAX_ACTIVE` | 5 |
| `GOV_QUORUM` | 50% от eligible |
| `GOV_PASS` | 85% от (yes + no) |
| `GOV_SLASH_NO` | 90% → сжигание депозита |
| `GOV_DEPOSIT` | 100 000 AETH |
| `GOV_MAGIC` | `0xA7E00001` |

### Policy (не консенсус, можно менять без форка)

`ORPHAN_MAX_COUNT=128`, `ORPHAN_MAX_BYTES=32 МиБ`, `ORPHAN_MAX_CHILDREN=8`,
`ORPHAN_MAX_HEIGHT_DELTA=64`, `MAX_PEERS=125`, `MAX_RB_SIZE=8 МиБ`,
`LOC_MAX_HASHES=64`, `RATE_WINDOW_SEC=10`, `MAX_MSGS_PER_WINDOW=1000`,
`MAX_BYTES_PER_WINDOW=8 МиБ`, `MAX_TX_PER_WINDOW=100`, `MAX_TX_PER_SENDER=100`,
`MAX_MEMPOOL=10000`, лимиты DOIS.

---

## Ретаргет сложности

Пересчёт только на высотах, кратных `RETARGET_INTERVAL`. Остальные блоки
наследуют `bits` родителя.

```
prev_h  = next_height - 1
from_h  = max(0, prev_h - RETARGET_INTERVAL)
a_last  = prev_h - mtp_lag(prev_h)
a_first = from_h - mtp_lag(from_h)
span    = a_last - a_first

actual   = MTP(prev_h) - MTP(from_h)
expected = span * TARGET_BLOCK_TIME
actual   = clamp(actual, expected/4, expected*4)

new_target = prev_target * actual / expected      # точная 256-бит арифметика
new_bits   = target_to_bits(new_target)
```

MTP — медиана timestamp до 11 последних блоков. `mtp_lag(h) = min(h+1, 11) / 2`.
При монотонных timestamp медиана совпадает с блоком `h - lag`, поэтому
`actual == expected` даёт неизменные `bits` — точка равновесия стабильна.

Дополнительные проверки времени в `connectBlockInternal`:

- `ts > MTP(parent)`;
- `ts > parent.ts` (монотонность);
- `ts <= now + 2h`;
- на шве ретаргета: `ts >= parent.ts - 2h` (защита от time-warp).

**Практическое следствие.** `START_BITS` не подобран под 600 с. Первые эпохи
блоки идут быстрее, ретаргет поднимает сложность шагами не более ×4. Выход на
равновесие занимает несколько эпох. Это ожидаемое поведение, не баг.

---

## Генезис и привязка параметров

Генезис содержит 2162 выхода. Его `txid` = SHA-256 от тела:

```
"AETHER-GENESIS-V8"
|| LE32(TARGET_BLOCK_TIME) || LE32(RETARGET_INTERVAL) || LE32(START_BITS)
|| LE32(HALVING) || LE32(MATURITY) || LE32(VESTING_MONTHS) || LE32(COOLING_BLOCKS)
|| LE32(POS_ACTIVATION_HEIGHT) || LE32(MAX_BLOCK_SIZE) || LE32(MAX_TX_SIZE)
|| LE32(MAX_TX_COUNT) || LE64(MIN_FEE) || LE64(BLOCK_REWARD) || LE64(MAX_SUPPLY)
|| LE32(EPOCH_SIZE) || LE32(DS_KIB) || LE32(SCRATCH_BYTES) || LE32(WALK)
|| LE32(GOVERNANCE_START) || LE32(VOTE_WINDOW) || LE32(GOV_TIMELOCK)
|| LE32(GOV_COOLDOWN) || LE64(GOV_QUORUM) || LE64(GOV_PASS)
|| LE64(GOV_SLASH_NO) || LE64(GOV_DEPOSIT) || LE32(GOV_MAX_ACTIVE)
|| LE32(PROTOCOL_VERSION) || LE32(MAX_REORG_DEPTH) || LE32(MAX_VOUT)
|| LE32(ADDR_VER) || LE32(VESTING_DEADLINE)
|| LE32(MAX_TX_PER_SENDER_IN_BLOCK) || LE32(GOV_MAGIC)
|| LE32(MINER_FEE_PERCENT)
|| LE32(nout)
|| для каждого выхода: LE32(len) || addr || LE64(amt) || LE32(lock)
~~~

`merkle = txid` (один txid → он сам), `ts = 1748736000`, `nonce = 314159`,
`bits = START_BITS`, `height = 0`.

**Смысл:** изменение любой закоммиченной константы меняет хеш генезиса.
Два бинарника с разными правилами не смогут обмениваться блоками —
`LOC` не найдёт общего предка. Это защита от случайного форка при правке
констант, а не только декларация.

### Процедура фиксации якоря

Пока в коде заглушка:

```cpp
constexpr const char* EXPECTED_GENESIS_HASH = "PASTE_GENESIS_HASH_HERE";
```

проверка **отключена**. Порядок включения:

1. Убедиться, что все консенсус-константы финальные
   (`MATURITY = 100`, `EPOCH_SIZE = 2048`, `POS_ACTIVATION_HEIGHT = 210000`,
   `TARGET_BLOCK_TIME = 600`).
2. Собрать, запустить один раз, забрать из вывода строку `GENESIS HASH: …`.
3. Вставить её вместо заглушки.
4. Пересобрать.
5. Удалить `aether_chain/` **на всех** нодах.
6. Раздать один и тот же бинарник.

После этого несовпадение генезиса даёт:

~~~
FATAL: genesis hash mismatch
  expected: <hash>
  got:      <hash>
```

и процесс не стартует.

> **Не фиксируйте якорь, пока в коде тестовые значения.** Хеш, снятый при
> `EPOCH_SIZE = 4` или `MATURITY = 0`, навсегда впишет эти значения в цепь.

---

## Экономика и эмиссия

```
reward(h) = h / HALVING >= 64 ? 0 : BLOCK_REWARD >> (h / HALVING)
```

| Эпоха | Высоты | Награда | Эмиссия за эпоху |
|---|---|---|---|
| 0 | 1 – 209 999 | 50 AETH | 10 499 950 |
| 1 | 210 000 – 419 999 | 25 AETH | 5 250 000 |
| 2 | 420 000 – 629 999 | 12.5 AETH | 2 625 000 |
| … | … | … | … |

Премайн генезиса — **1 260 000 AETH (6%)**:

| Роль | Сразу | Вестинг | Итого |
|---|---|---|---|
| Founder | 50 | 209 950 | 210 000 |
| «Elon» (метка) | 0 | 105 000 | 105 000 |
| «Muller» (метка) | 0 | 105 000 | 105 000 |
| Эко-фонд | 840 000 | 0 | 840 000 |
| **Всего** | **840 050** | **419 950** | **1 260 000** |

Комиссии не сжигаются — перераспределяются. Единственный законный сжигатель —
слэшинг депозита при управлении. Отсюда проверяемый инвариант:

```
supply == premine + Σ reward(h), h = 1..height   (минус слэшинг)
```

Расхождение = потерянные или созданные монеты. Сравнение `supply` с суммой
UTXO этот класс ошибок **не ловит**: при неверном откате обе величины падают
одинаково.

---

## Вестинг и форфейт

Каждое распределение (кроме 50 AETH основателя и эко-фонда) разбито на
**720 равных срезов**:

```
slice = total / VESTING_MONTHS
lock(i) = (i + 1) * COOLING_BLOCKS       # COOLING_BLOCKS = 4380
```

4380 блоков ≈ 30.4 суток при 600 с. Последний срез получает остаток от
деления, чтобы сумма была точной.

- Срез тратится только при `height >= lock`.
- **Востребование (claim)** — самоперевод на свой адрес. Новый UTXO имеет
  `lock = 0` и `h = текущая высота`, то есть выходит из-под действия форфейта.
- На высоте `VESTING_DEADLINE = 780 × 4380 = 3 416 400` (≈65 лет) все
  **не востребованные** генезис-срезы с `lock > 0` одноразово переводятся
  эко-фонду: меняется `addr`, снимается `lock`. Суммы не меняются.
- Форфейт записывается в `b.spent`, поэтому корректно откатывается при реорге.

Индекс эко-фонда вычисляется как `3 × VESTING_MONTHS + 1`, а не хардкодится —
при изменении числа срезов адрес остаётся правильным.

Клавиши: `V` — статус вестинга, `K` — востребование разблокированных срезов
(батчами по 400 UTXO, чтобы уложиться в `MAX_TX_SIZE`).

---

## PoW + лотерея комиссий

Майнинг **не прекращается** после первого халвинга. Добавляется второй слой.

### До `POS_ACTIVATION_HEIGHT`

```
coinbase: 1 выход
  [0] майнер ← reward + все комиссии
```

### После `POS_ACTIVATION_HEIGHT`

Получатель лотереи определяется **до** сборки coinbase, из цепи:

```
window   = min(height, 210000)
fold     = BE64(parent_hash[0..7])
idx      = fold % window
payee    = coinbase_address( block[height - window + idx] )
```

То есть победитель — адрес майнера одного из последних 210 000 блоков.
Никакого стейкинга, блокировки монет или реестра валидаторов нет.

```
если payee пуст или payee == майнер:
    coinbase: 1 выход → майнер ← reward + fees
иначе:
    coinbase: 2 выхода
      [0] майнер ← reward + fees * MINER_FEE_PERCENT / 100      # 20%
      [1] payee  ← fees - miner_cut                             # 80%
```

Проверяется в `pos_coinbase_ok()` точными суммами, без округлений в пользу
майнера. Расщепление нужно, чтобы у майнера оставался стимул включать
транзакции: при 100% отдаче лотерее пустой блок был бы экономически выгоднее.

**Известная слабость.** Майнер блока N может отбирать nonce так, чтобы
`hash(N)` выбрал его собственный адрес получателем для N+1. Это требует
находить много валидных PoW-решений на блок, то есть доступно только при
большой доле хешрейта. Commit-reveal / VRF не реализованы.

---

## Управление (governance)

Молчит до `GOVERNANCE_START = 420 000` (второй халвинг).

### Изменяемые параметры

| id | Параметр | Диапазон |
|---|---|---|
| 1 | `P_MAX_BLOCK_SIZE` | 100 000 … 8 МиБ |
| 2 | `P_MIN_FEE` | 1 … 100 000 000 sat |
| 3 | `P_MAX_TX_COUNT` | 1 … 10 000 |

Шаг изменения ограничен: `step_ok()
разрешает не более ×2 / ÷2 от текущего
значения. Резкие скачки невозможны.

### Жизненный цикл

```
OUT_PROP (депозит ровно GOV_DEPOSIT)
  → предложение открыто на VOTE_WINDOW блоков
  → голоса OUT_VOTE (монеты должны родиться ДО start_h)
  → через GOV_TIMELOCK после end_h: подсчёт
       passed = yes >= elig*50%  AND  yes >= (yes+no)*85%
       slash  = no  >= elig*90%  → депозит сжигается
  → при passed параметр пишется в plog_ и действует с этой высоты
~~~

Голосующие монеты остаются на своём адресе: выход меняет `kind` на
`OUT_VOTE`, но не владельца. После подсчёта `kind` возвращается в `OUT_PAY`.

Все изменения состояния записываются в `GovUndo` и откатываются при реорге
(`undo_gov`), включая номера предложений и журнал параметров.

Ограничения: не более 5 активных предложений, кулдаун `GOV_COOLDOWN` блоков
после окончания предыдущего окна.

Клавиша `G` в меню кошелька: список, `P` — предложить, `V` — голосовать.

---

## Транзакции и UTXO

### Ключ outpoint

Единый генератор, используется везде:

```cpp
outpoint_key(id, idx) = hex_lowercase(id[0..31]) + "_" + decimal(idx)
```

Один формат в цепи, мемпуле, майнере и кошельке. Разнобой hex/dec был
источником реального багa (индексы ≥ 10 не совпадали) — устранён.

### Txid

`SHA-256` канонического тела **без подписей**:
`coinbase_flag [height] || vin(txid,idx) || vout(addr,amt,kind,prop,choice,value) || fee || lock`.

Coinbase дополнительно коммитит высоту — иначе одинаковая награда давала бы
одинаковый txid.

### Merkle

Нечётный уровень дополняется константой `0xA7 00…00`, **не дублированием**
последнего хеша. Дублирование даёт коллизию `[a,b,c]` ≡ `[a,b,c,c]`
(CVE-2012-2459).

### Проверки в `connectBlockInternal`

- ровно одна coinbase, и она `txs[0]`;
- `txid == canonical_txid`;
- нет дубликатов txid и дубликатов входов;
- каждый вход существует, `kind == OUT_PAY`, зрелый, не залочен;
- подпись валидна, `pub2addr(pub) == addr` входа;
- `fee == in_sum - out_sum` **точно**, и `fee >= param_at(h, P_MIN_FEE)`;
- `lock <= height`;
- лимиты размера блока/транзакции/числа выходов/числа TX от отправителя;
- coinbase против честной суммы комиссий;
- `supply + subsidy <= MAX_SUPPLY`.

### Реорг

- глубина ограничена `MAX_REORG_DEPTH = 64`;
- общий предок обязан быть в индексе цепи, иначе отказ **до** любого
  изменения состояния;
- откат возвращает входы из `b.spent`, стирает выходы, откатывает управление;
- `spent` восстанавливается при каждой загрузке реплеем блоков
  (`rebuild_utxo`), а не читается из кэша — это закрывает потерю монет
  при реорге после перезапуска;
- откатанные транзакции возвращаются в мемпул и перепроверяются.

---

## Кошелёк

### Создание

BIP39: 128 или 256 бит энтропии из `CryptGenRandom` / `/dev/urandom` →
12 или 24 слова → `PBKDF2-HMAC-SHA512(phrase, "mnemonic", 2048)` → seed →
`SHA-256(seed || "Aether seed v1")` → приватный ключ → secp256k1 →
HASH160 → Base58Check с версией `0x17` → адрес `AETH_…`.

Отказ источника энтропии → `abort()`. Молчаливая генерация ключа из
неинициализированной памяти невозможна.

### Шифрование на диске

Формат `AEW1`:

~~~
magic(4) ver(1) salt(16) len(4) ciphertext(len) mac(32)
~~~

- KDF: `PBKDF2-HMAC-SHA512(password, salt, 200 000)` → 64 байта →
  ключ шифрования (32) + ключ MAC (32);
- шифр: AES-256-CTR на собственном `encrypt_block`;
- целостность: `HMAC-SHA256(mac_key, salt || ciphertext)`, сравнение
  за постоянное время;
- запись: временный файл → `MoveFileExA(REPLACE_EXISTING | WRITE_THROUGH)`
  (Windows) / `rename` (POSIX). Окна потери файла нет.

Пароль минимум 8 символов, три попытки при разблокировке. Пароль нигде не
хранится — только производные ключи в памяти на время сессии.

### Восстановление

Сид-фраза → тот же приватный ключ → тот же адрес. Пароль задаётся заново.

> **Пароль защищает файл. Сид-фраза защищает деньги.**
> Потеряли пароль, но есть фраза — восстановите. Потеряли фразу — нет.
> Фразу записывают на бумаге. Экран, чат, скриншот и лог — не хранилище.

---

## P2P-протокол

Собственный, поверх TCP. Порт по умолчанию **31415**; при занятости
сканируется `base … base+16`.

| Префикс | Формат | Назначение |
|---|---|---|
| `HI` | `'H','I' + cookie(8)` | префикс-приветствие, снимает embryonic-статус |
| `CHAIN` | `'C','H','A','I','N' + height(4)` | объявление своей высоты |
| `LOC` | `'L','O','C' + count(4) + count×32` | locator: курсор пира + разреженный список до генезиса |
| `REQBLK` | `'R','E','Q','B','L','K' + from(4)` | запрос блоков с высоты |
| `BL` | `'B','L' + size(4) + block` | блок |
| `TX` | `'T','X' + size(4) + tx` | транзакция |
| `ADDR` | `'A','D','D','R' + port(2) + count(2) + entries` | обмен адресами |
| `GADDR` | `'G','A','D','D','R'` | запрос адресов |

### Синхронизация

1. Обмен `HI`, затем `CHAIN` и `LOC`.
2. Получатель ищет первый знакомый хеш → общий предок.
3. Нет общего предка → соединение закрывается (чужая цепь).
4. Пир впереди → `send_blocks(common+1)`, при отставании → `REQBLK`.
5. Блок с неизвестным родителем → в orphan-карту, курсор пира обновляется,
   `REQBLK` на `height-128`.

### Лимиты

| Что | Значение |
|---|---|
| Ответ на `REQBLK` | ≤ 32 блока и ≤ 8 МиБ |
| Буфер приёма на пира | 8 МиБ, при переполнении — разрыв |
| Сообщений / 10 с | 1000 |
| Байт / 10 с | 8 МиБ |
| TX / 10 с на пира | 100 |
| `LOC` | не чаще 1/с на пира |
| `REQBLK` | не чаще 1/2 с на пира |
| `ADDR` в сообщении | ≤ 32 |
| Locator | ≤ 64 хеша |
| Таймаут тишины | 300 с |

### Поиск пиров

`addrbook_` до 128 записей, не более 2 на /16-подсеть, TTL 7 суток,
разделение на `tried` / `new`. Сохраняется в `peers.dat`. Seed-адреса
не раздаются наружу. Loopback освобождён от банов.

---

## Наблюдатели: DOIS / Aegis / AntiAbuse

**Ни один из них не входит в консенсус.** Возвращаемое значение не влияет
на приём блока. В консенсус попадают только объективные правила.

### DOIS

Наблюдатель за майнерами: trust / survival, детект подозрения на ASIC по
заявленной памяти, окно 1008 блоков, естественный отбор неактивных.
Плюс эволюционный журнал (`DOIS`): здоровье, «болезни», «размножение»
патчей — детерминированно от хеша блока, для наблюдения и графиков.

Метка «основатель» — запись в журнале, **не привилегия**: проверки проходятся
как у любого майнера.

### Aegis

Карма IP: события `GARBAGE / FLOOD / BAD_POW / JUNK / HUGE` снижают её,
время восстанавливает. Пороги → shadow или временный бан. Сохраняется
в `aegis.dat`.

### AegisShield

Уровень сокетов: embryonic-слоты с 3-секундным таймаутом на префикс,
лимиты на /24 и /16, token bucket, адаптивное давление. Не вызывает
`pow_ok` и не трогает цепь.

### AntiAbuse

Скоринг в **shadow-режиме**: считает, что бы он сделал, но не банит.
Позволяет сравнить правила с Aegis на живом трафике перед включением.
Клавиши `T` — статистика, `Y` — shadow-лог.

---

## Декаплинг и Конституция

**Декаплинг** — счётчик допустимых изменений кода: до `CODE_IMMUTABLE_BLOCK`
(52 560 ≈ 1 год) разрешено не более `MAX_PATCHES = 18` патчей, после —
состояние `FROZEN`. Клавиша `D`.

**Конституция v8.0** — 13 статей, выводимых клавишей `C`: эмиссия, халвинг,
вестинг, DOIS, декаплинг, управление, PoS после халвинга, иммунитет
основателя, запрет цензуры, эко-фонд, невостребованное → эко-фонд,
кулдаун патчей, сама Конституция.

Это декларация намерений в коде, а не механизм принуждения. Статьи,
подкреплённые консенсусом, отмечены `[X]`.

---

## Сборка

### Требования

- C++17 компилятор с `unsigned __int128` (GCC / Clang, 64-бит).
  **MSVC не подходит** — нет `__int128`.
- 4 ГБ свободной RAM минимум, 8 ГБ комфортно.
- ~2 ГБ на диске под цепь (растёт линейно).

### Windows (MinGW / TDM-GCC) — проверено

```bash
g++ -std=c++17 -O2 -pthread Aether/aether.cpp -o Aether.exe ^
    -lws2_32 -ladvapi32 -luser32 -lkernel32 -lpsapi ^
    -static-libgcc -static-libstdc++
```

Пояснения:

| Флаг | Зачем |
|---|---|
| `-lws2_32` | сокеты |
| `-ladvapi32` | `CryptGenRandom` |
| `-luser32` | clipboard, `GetKeyState` |
| `-lpsapi` | `GetProcessMemoryInfo` (диагностика RSS) |
| `-static-libgcc -static-libstdc++` | один exe без сторонних DLL рядом |

`#pragma comment(lib, "psapi.lib")` работает только в MSVC. MinGW его
игнорирует — `-lpsapi` обязателен явно, иначе
`undefined reference to GetProcessMemoryInfo`.

Альтернатива без `-lpsapi`: заменить вызов на `K32GetProcessMemoryInfo`
(экспортируется kernel32).

**Dev-C++ / Embarcadero:** `Project → Project Options → Parameters → Linker`,
добавить `-lpsapi` после `-lkernel32`. Затем **Rebuild All**, не Compile —
иначе Makefile не перегенерируется.

Не добавляйте `-flto` на TDM-GCC 9.x: на одном большом TU бывают падения
`lto-wrapper`.

### Linux / macOS — не готово

POSIX-ветки уже есть для файловой системы, энтропии, ввода пароля,
атомарной записи, RSS. **Но вне `#ifdef _WIN32` остались:**

- краш-логгер (`EXCEPTION_POINTERS`, `CaptureStackBackTrace`, `SetUnhandledExceptionFilter`);
- `diag::` (`TerminateProcess`);
- консоль (`ReadConsoleInputA`, `GetConsoleMode`, `OpenClipboard`, `GetKeyState`);
- P2P (`closesocket`, `ioctlsocket`, `WSAGetLastError`, `SD_BOTH`, `u_long`);
- `system("cls")`;
- `#ifdef WIN32` вместо `_WIN32` в двух местах.

Порт требует платформенного слоя (~600–900 строк). См. дорожную карту.

---

## Первый запуск

~~~
Aether.exe [port]
```

Последовательность:

1. **PoW regression.** Строится dataset эпохи 0 (~1 ГиБ, несколько секунд),
   сверяется вектор. `FAIL` → выход.
2. **Выбор языка.** `1` — RU, `2` — EN.
3. **Кошелёк.** Если `wallet.key` нет — создание: пароль дважды, затем
   показ сид-фразы. Если файл зашифрован — запрос пароля. Если найден
   старый plaintext-кошелёк — предложение зашифровать.
4. **Цепь.** Загрузка `blocks.dat`, реплей UTXO и `spent`, проверка генезиса.
   Если цепи нет — создание генезиса и печать `GENESIS HASH`.
5. **P2P + майнинг.** Прослушивание порта, подключение к сидам,
   `hardware_concurrency()` потоков майнинга.

При первом запуске вы увидите:

```
GENESIS HASH: <64 hex>
Выходов: 2162
Вставь эту строку в EXPECTED_GENESIS_HASH и пересобери.
```

Это нормально. Процедура — в разделе «Генезис и привязка параметров».

---

## Файлы данных

Все пути относительные, каталог `aether_chain/` создаётся рядом с рабочей
директорией процесса.

| Файл | Содержимое | Восстанавливается из |
|---|---|---|
| `blocks.dat` | все блоки (заголовок + транзакции) | — источник истины |
| `utxos.dat` | кэш UTXO-множества | реплей `blocks.dat` |
| `gov.dat` | предложения, журнал параметров, undo | реплей `blocks.dat` |
| `wallet.key` | приватный ключ, зашифрован `AEW1` | сид-фраза |
| `wallet.mnemonic` | сид-фраза, зашифрована `AEW1` | бумага |
| `peers.dat` | addrbook | сиды + `ADDR` |
| `aegis.dat` | карма IP | — |
| `dois.dat` | эволюционный журнал | — |
| `tx_history.dat` | локальная история кошелька | — |
| `own_txids.dat` | свои txid (чтобы не показывать сдачу как входящую) | — |
| `backup.dat`, `backup_utxos.dat` | копии после каждого блока | — |
| `aether_crash.log`, `aether_crash.txt` | диагностика падений | — |

**Важно.** `utxos.dat` и `gov.dat` — кэши. При загрузке состояние всегда
перестраивается реплеем блоков. Рассинхрон между файлами после аварийного
завершения не приводит к неверному состоянию.

**Два exe в одной рабочей папке поделят `aether_chain/`.** Держите каждый
экземпляр в своём каталоге.

---

## Клавиши консоли

### Главное меню

| Клавиша | Действие |
|---|---|
| `Q` | выход |
| `W` | войти в кошелёк |
| `B` | баланс |
| `M` / `S` / `V` / `N` / `R` | статистика майнинга |
| `O` | DOIS + локальный хешрейт |
| `G` | Aegis |
| `X` | активные баны |
| `D` | декаплинг |
| `C` | Конституция |
| `P` | число пиров |
| `E` | эволюционный журнал DOIS |
| `T` | AntiAbuse + профиль PoW |
| `Y` | AntiAbuse shadow-лог |
| `H` | помощь |

### Меню кошелька

| Клавиша | Действие |
|---|---|
| `A` | адрес |
| `B` | баланс |
| `S` | отправить |
| `V` | статус вестинга |
| `K` | востребовать разблокированные срезы |
| `I` | история |
| `G` | управление (голосование) |
| `C` | сменить / восстановить кошелёк |
| `M` | показать сид-фразу |
| `Z` | выход из кошелька |
| `H` | помощь |

Ввод адреса и суммы поддерживает `Ctrl+V`; вставка длиннее 128 символов
отклоняется.
---

## Тестовая сеть из двух нод

Каждый экземпляр — в своей папке, бинарник **один и тот же**.

```
C:\aether\A\Aether.exe
C:\aether\B\Aether.exe
```

Окно 1:
```
cd /d C:\aether\A
Aether.exe 31415
```

Окно 2:
```
cd /d C:\aether\B
Aether.exe 31416
```

Сиды `127.0.0.1:31415…31422` уже в коде, ноды найдут друг друга.
Клавиша `P` показывает число пиров, `M` — высоту.

Ожидаемо в логе:
```
🔗 Подключено к 127.0.0.1:31415
📤 LOC sent (9 hashes, cursor=no)
📦 Принят Block #N txs=1
```

Если видите `⚠️ LOC: no common ancestor, closing` — у нод разные генезисы.
Причины: разные константы в бинарниках, либо один exe подхватил данные
другого.

---

## Протокол проверки

Ручной, воспроизводимый. Автоматического набора пока нет.

### T1 — PoW vector

Запускаться должен с `[PoW REGRESSION] PROD vector: OK`.
Проверяет Argon2d + BLAKE2b + обход против независимой реализации.

### T2 — Переход эпох

Временно `EPOCH_SIZE = 4`, полное число потоков. Смотреть `RSS` и `cache`:

```
EPOCH n  RSS=…  cache=2/2  building=no
```

Ожидаемо: пила 2 → 3–4 → 2 ГиБ, без монотонного роста, без `BUG: cache > 2`.
**После теста вернуть `EPOCH_SIZE = 2048` и стереть цепь** — значение входит
в хеш генезиса.

### T3 — Синхронизация

Две ноды, одинаковый генезис. Одинаковая высота, `P >= 1`, блоки ходят
в обе стороны.

### T4 — Перевод

`W → S`, дождаться блока с `txs=2`, проверить баланс получателя.

### T5 — Restart + reorg (главный)

Проверяет восстановление потраченных входов после перезапуска.

1. Нода A одна: домайнить до зрелости монет, отправить перевод, дождаться
   блока с `txs=2`. Записать высоту, txid, баланс.
2. Остановить A. Скопировать `aether_chain/` → `snap_common`.
3. Нода B из общего снимка майнит **более тяжёлую** ветку без перевода
   (на 4+ блока выше).
4. Запустить A. В логе обязательно:
```
[DIAG] blocks=… need_spent=N have_spent=N     (N > 0, числа равны)
   → trying reorg to height …
   ✅ Reorg success to #…
```
5. Проверить инвариант эмиссии:
```
supply == premine + Σ reward(h)
```
   Баланс отправителя должен восстановиться.

`have_spent = 0` при `need_spent > 0` → входы не восстанавливаются, монеты
сгорают при откате. Это провал теста.

### T6 — Конфликт входов

Создать UTXO с индексом ≥ 10, отправить две транзакции, тратящие его.
Вторая должна быть отклонена мемпулом; кошелёк не должен выбирать занятый
UTXO (`spent_keys()`).

### T7 — Аварийное завершение

Убить процесс во время `save()`. Перезапустить. Состояние должно совпасть
с реплеем блоков — кэши `utxos.dat` / `gov.dat` не должны влиять.

---

## Что проверено запуском

- **PoW вектор** — совпадение с независимой реализацией (Python + `argon2-cffi`),
  5 сверок.
- **Генезис** — 2162 выхода, суммы сходятся с ожидаемыми.
- **Майнинг** — 16 потоков, 213–277 H/s, блоки принимаются.
- **Переходы эпох** — `cache=2/2`, RSS стабилен ~2088 МиБ, без OOM и без
  роста от перехода к переходу; построение сериализовано.
- **P2P** — подключение, `LOC`, `REQBLK`, синхронизация, IBD, orphan-карта.
- **Реорг** — откат и подключение более тяжёлой ветки.
- **Кошелёк** — создание, шифрование, разблокировка, восстановление из фразы,
  создание и подпись транзакций.
- **Перевод** — включение в блок, зачисление получателю.
- **Save/load** — атомарная запись, реплей при загрузке.

## Что реализовано, но не прогонялось на реальных высотах

- **Лотерея комиссий** (`POS_ACTIVATION_HEIGHT = 210 000`) — код есть,
  расщепление 20/80 проверяется в консенсусе, но цепь до этой высоты не дошла.
- **Управление** (`GOVERNANCE_START = 420 000`) — предложения, голоса,
  кворум, таймлок, слэшинг, undo написаны, но не исполнялись.
- **Форфейт вестинга** (`VESTING_DEADLINE = 3 416 400`) — механизм есть,
  высота недостижима в тестах.
- **Вестинг-разблокировка** — первый срез открывается на 4380 блоке.

Эти пути следует считать непроверенными до отдельного теста с временно
пониженными высотами активации (и обязательным возвратом значений перед
фиксацией якоря).

---

## Известные ограничения

Честный список. Он должен сокращаться, а не исчезать.

### Блокеры запуска сети

| Что | Состояние |
|---|---|
| `EXPECTED_GENESIS_HASH` | заглушка → проверка отключена. Разные константы пройдут молча |
| `MINER_FEE_PERCENT` | консенсусный параметр, но пока не закоммичен в тело генезиса |
| Сборка под Linux/macOS | не собирается: Windows-код вне `#ifdef` |
| Публичный сид | закомментирован, нет VPS |

### Архитектура

| Что | Следствие |
|---|---|
| Цепь и UTXO целиком в RAM | масштабирование не проверено за пределами тысяч блоков; нужен mmap/БД |
| Ключ UTXO — строка ~70 байт | оверхед памяти на миллионы выходов |
| `utxo2 = utxo_` копия на блок | линейная стоимость подключения блока |
| Нет чекпоинтов | теоретический реорг от генезиса при достаточной работе |

### Криптография

| Что | Следствие |
|---|---|
| `pt_mul` — double-and-add | время зависит от битов ключа → timing side-channel |
| `mul_mod_n` — 256 сложений | подпись/верификация медленнее необходимого в разы |
| Подписи не канонический DER | несовместимость с внешними кошельками (осознанно) |
| Внешнего аудита не было | самописная крипта не проверена третьей стороной |

### Экономика

| Что | Следствие |
|---|---|
| Лотерея по `parent_hash` | майнер с большой долей хешрейта может grinding'ом влиять на выбор |
| Премайн 6% | не fair-launch; заявлено открыто |
| Вестинг 60 лет | не венчурная норма; осознанное решение |

### Процесс

| Что | Следствие |
|---|---|
| Один разработчик | bus factor = 1, нет peer review |
| Тесты ручные | нет CI, нет регрессионного набора кроме PoW |
| `tx_history_` без мьютекса | `on_drop` вызывается из потоков P2P/майнера — гонка |

---

## Модель угроз

| Угроза | Защита | Статус |
|---|---|---|
| Кража файла кошелька | AES-256-CTR + HMAC, PBKDF2 200k | реализовано |
| Потеря пароля | восстановление из BIP39 фразы | реализовано |
| Генерация ключа из мусора | `abort()` при отказе энтропии | реализовано |
| Подмена блока | PoW + merkle + canonical txid + подписи | реализовано |
| Двойная трата в блоке | проверка входов, `seen_vin`, мемпул-конфликт | реализовано |
| Merkle-колляция | паддинг константой вместо дублирования | реализовано |
| Time-warp | MTP + монотонность + шов ретаргета | реализовано |
| Глубокий реорг | `MAX_REORG_DEPTH = 64` | реализовано |
| Flood / oversized | rate-limit, буфер 8 МиБ, лимиты блоков/TX | реализовано |
| Eclipse | бакеты по /16, addrbook, tried/new | частично |
| Флуд сиротами | 128 блоков / 32 МиБ / 8 детей | реализовано |
| Потеря монет при откате после рестарта | реплей `spent` при загрузке | реализовано |
| Timing-атака на ECDSA | — | **не защищено** |
| Grinding лотереи | — | **не защищено** |
| ASIC / GPU-фермы | 1 ГиБ memory-hard | замедляет, не блокирует |
| Локальная подмена `blocks.dat` | проверка генезиса (после фиксации якоря) | частично |

---

## Дорожная карта

Порядок — по зависимости, не по привлекательности.

### До первой публичной сети

1. Закоммитить `MINER_FEE_PERCENT` в тело генезиса.
2. Мьютекс на `tx_history_` (`on_drop` из воркеров).
3. Зафиксировать `EXPECTED_GENESIS_HASH`, стереть данные на всех нодах.
4. Прогнать T5 (restart + reorg с переводом) до `gap = 0`.
5. Тест с пониженными высотами активации: лотерея, управление, форфейт.

### Инфраструктура

6. Платформенный слой: сокеты, консоль, краш-логгер → Linux-сборка.
7. Публичный сид на VPS (Linux дешевле и не ребутится на обновления).
8. CI: сборка + PoW-вектор на каждый push.

### Масштабирование

9. Блоки и UTXO на диск (mmap / LMDB), LRU-кэш в памяти.
10. Инкрементальный подсчёт `eligible` в управлении вместо полного прохода.
11. Убрать двойную аллокацию в Argon2d (арена прямо в буфер) — минус 1 ГиБ пика.

### Безопасность

12. Constant-time `pt_mul` (Montgomery ladder) + тест на 200 скаляров.
13. `mul_mod_n` через школьное умножение + редукцию по N, с тест-векторами.
14. Внешняя проверка криптопримитивов.
15. Commit-reveal / VRF для лотереи.

### Гигиена

16. Удалить мёртвое: `gen_wallet_bip39`, `MIN_STAKE`, `POS_TRANSITION_BLOCK`,
    `undo_`, `spent_`, `hex32`, `findAnywhere`, `wallet_new`, `wallet_restore`,
    старый `Peer` + `NetMessage`, `namespace rx`, макрос `CHECK`.
17. Один файл `wallet.dat` вместо пары `wallet.key` + `wallet.mnemonic`.
18. Разнести файл на модули — или хотя бы на секции с явными границами.

---

## Структура репозитория

```
AETHER/
├── Aether/
│   └── aether.cpp      # вся нода: крипта, консенсус, P2P, кошелёк, майнер
├── README.md           # этот файл (RU)
├── README.en.md        # английская версия
├── LICENSE             # MIT
└── NOTICE              # атрибуция BIP39 wordlist
```

Один файл — осознанное решение: поверхность аудита равна одному файлу,
зависимостей нет, сборка — одна команда. Цена — навигация и порог входа
для контрибьюторов. Компромисс принят открыто.

---

## Благодарности и лицензии

AETHER использует следующие публичные работы. Все перечислены полностью.

### Консенсус и структура

- **Bitcoin whitepaper** (Satoshi Nakamoto, 2008) — UTXO-модель, nBits,
  халвинг, chain work, структура синхронизации, обработка сирот.
- **Peercoin** (Sunny King, 2012) — концепция proof-of-stake.
- **MTP** (John Tromp, 2016) — концепция PoW с большим объёмом памяти.
- **BIP66** — строгость формата подписи (идея, не код).

### Криптография

- **RFC 9106** — Argon2 (Biryukov, Dinu, Khovratovich).
- **RFC 7693** — BLAKE2 (Aumasson, Neves, Wilcox-O'Hearn, Winnerlein).
- **FIPS 180-4** — SHA-256 / SHA-512.
- **FIPS 197** — AES.
- **SEC 2** — кривая secp256k1.
- **RFC 6979** — детерминированный ECDSA `k`.
- **RFC 8018** — PBKDF2.
- **RIPEMD-160** (Dobbertin, Bosselaers, Preneel).
- **BIP39** (Palatinus, Rusnak, Voisine, Bowe, 2013) — формат мнемоники
  и английский список 2048 слов.

### Что именно заимствовано

- **Английский wordlist BIP39** — включён дословно, лицензия MIT.
  Атрибуция в `NOTICE`.
- **Всё остальное** — спецификации и whitepaper'ы, не исходный код.
  Используются алгоритмы, не референсные реализации. Ни одной строки
  из этих проектов в AETHER нет.

### Лицензия

**MIT.** См. `LICENSE`.

Код открыт. Читайте, сравнивайте, судите сами.

---

## Обратная связь

Нашли ошибку в консенсусе, криптографии или экономике — откройте issue
с минимальным воспроизведением: версия/константы, шаги, ожидаемое и
фактическое поведение, лог.

Особенно ценны:

- расхождение `supply` с инвариантом эмиссии;
- `have_spent = 0` при `need_spent > 0` после перезапуска;
- несовпадение PoW-вектора на другой платформе;
- реорг, приводящий к потере или созданию монет;
- любая разница хешей между двумя нодами с одинаковым генезисом.

Pull request'ы: одна правка — один коммит, с описанием, ломает ли она
консенсус. Правки, меняющие закоммиченные константы, требуют новой
фиксации якоря и стирают цепь — это надо указывать явно.

---

## Зачем это существует

Не для рыночного цикла. Не для казны. Не для команды.

Для веры в то, что публично доступное должно оставаться доступным —
монета, реестр, способ держать своё — людям без юристов, без фондов,
без организации за спиной.

Это писалось в одиночку, в свободные часы. Оно не закончено.
Но оно честно о том, что есть и чего нет.

*Веруй и участвуй.*
