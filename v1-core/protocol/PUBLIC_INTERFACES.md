# Public Interfaces Documentation - Bucket Protocol CDP

This document details all public-facing interfaces for users to interact with the Bucket Protocol CDP system.

## Table of Contents
- [CDP Operations (buck.move)](#cdp-operations-buckmove)
- [Stability Pool (tank.move)](#stability-pool-tankmove)
- [Staking (well.move)](#staking-wellmove)
- [Peg Stability Module (reservoir.move)](#peg-stability-module-reservoirmove)
- [Cross-Protocol Pipes (pipe.move)](#cross-protocol-pipes-pipemove)
- [Position Management (strap.move)](#position-management-strapmove)
- [View Functions](#view-functions)

---

## CDP Operations (buck.move)

### Position Management

#### `borrow<T>`
**Location:** `sources/buck.move:159`

**Signature:**
```move
public fun borrow<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    collateral_input: Balance<T>,
    buck_output_amount: u64,
    insertion_place: Option<address>,
    ctx: &mut TxContext,
) -> Balance<BUCK>
```

**Purpose:** Opens a new position or adds to existing position by depositing collateral and borrowing BUCK.

**Parameters:**
- `collateral_input`: Collateral to deposit
- `buck_output_amount`: Amount of BUCK to borrow (before fees)
- `insertion_place`: Optional hint for position ordering (gas optimization)

**Returns:** Balance<BUCK> of borrowed stablecoin

**Fees:** Borrowing fee is charged (max(base_rate, min_fee) to max_fee)

**Requirements:**
- Position must maintain minimum collateral ratio (typically 110%)
- Debt must be >= min_bottle_size
- System must not be in recovery mode

---

#### `top_up_coll<T>`
**Location:** `sources/buck.move:198`

**Signature:**
```move
public fun top_up_coll<T>(
    protocol: &mut BucketProtocol,
    collateral_input: Balance<T>,
    for: address,
    insertion_place: Option<address>,
    clock: &Clock,
)
```

**Purpose:** Add collateral to an existing position without borrowing more BUCK.

**Parameters:**
- `collateral_input`: Additional collateral to deposit
- `for`: Address of position owner
- `insertion_place`: Optional hint for position ordering

**Use Case:** Improve collateral ratio to avoid liquidation

---

#### `withdraw<T>`
**Location:** `sources/buck.move:212`

**Signature:**
```move
public fun withdraw<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    collateral_amount: u64,
    insertion_place: Option<address>,
    ctx: &TxContext,
) -> Balance<T>
```

**Purpose:** Withdraw collateral from position.

**Parameters:**
- `collateral_amount`: Amount of collateral to withdraw

**Returns:** Balance<T> of withdrawn collateral

**Requirements:**
- Position must remain above minimum collateral ratio after withdrawal
- System must not be in recovery mode
- Caller must be position owner

---

#### `repay_debt<T>`
**Location:** `sources/buck.move:236`

**Signature:**
```move
public fun repay_debt<T>(
    protocol: &mut BucketProtocol,
    buck_input: Balance<BUCK>,
    clock: &Clock,
    ctx: &TxContext,
) -> Balance<T>
```

**Purpose:** Repay BUCK debt and receive collateral proportionally.

**Parameters:**
- `buck_input`: BUCK to repay

**Returns:** Balance<T> of released collateral (proportional to debt repaid)

**Effects:**
- Burns repaid BUCK
- Returns proportional collateral
- If fully repaid, position is closed
- Remaining debt must be >= min_bottle_size or zero

---

#### `transfer_bottle<T>`
**Location:** `sources/buck.move:1583`

**Signature:**
```move
public fun transfer_bottle<T>(
    protocol: &mut BucketProtocol,
    clock: &Clock,
    new_debtor: address,
    ctx: &TxContext,
)
```

**Purpose:** Transfer ownership of a position to another address.

**Parameters:**
- `new_debtor`: New owner address

---

### Redemptions

#### `redeem<T>`
**Location:** `sources/buck.move:257`

**Signature:**
```move
public fun redeem<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    buck_input: Balance<BUCK>,
    insertion_place: Option<address>,
) -> Balance<T>
```

**Purpose:** Redeem BUCK for underlying collateral at face value (1 BUCK = $1 worth of collateral).

**Parameters:**
- `buck_input`: BUCK to redeem

**Returns:** Balance<T> of collateral (minus redemption fee)

**Fees:** Redemption fee = base_rate + volume-based component (capped at max_fee)

**Mechanism:**
- Redeems against lowest collateral ratio positions first
- Burns redeemed BUCK
- Redemption fee added to base rate

**Use Case:** Arbitrage when BUCK trades below $1

---

### Liquidations

#### `is_liquidatable<T>`
**Location:** `sources/buck.move:302`

**Signature:**
```move
public fun is_liquidatable<T>(
    protocol: &BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    debtor: address
) -> bool
```

**Purpose:** Check if a position is eligible for liquidation.

**Returns:** `true` if position is below minimum collateral ratio

---

#### `liquidate_under_normal_mode<T>`
**Location:** `sources/buck.move:312`

**Signature:**
```move
public fun liquidate_under_normal_mode<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    debtor: address,
) -> Balance<T>
```

**Purpose:** Liquidate an unhealthy position when system is in normal mode.

**Parameters:**
- `debtor`: Address of position to liquidate

**Returns:** Balance<T> of liquidation rebate (0.5% of collateral)

**Requirements:**
- Position ICR < MCR (typically 110%)
- System TCR > Recovery threshold (typically 150%)
- Tank has sufficient BUCK

**Mechanism:**
- Tank absorbs debt (burns BUCK)
- Collateral distributed: rebate to liquidator (0.5%), protocol fee (0.5%), rest to tank
- If tank insufficient, remaining debt redistributed to other positions

**Rewards:** Liquidator receives 0.5% of collateral as rebate

---

#### `liquidate_under_recovery_mode<T>`
**Location:** `sources/buck.move:326`

**Signature:**
```move
public fun liquidate_under_recovery_mode<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    debtor: address,
) -> Balance<T>
```

**Purpose:** Liquidate position when system is in recovery mode (TCR < recovery threshold).

**Returns:** Balance<T> of liquidation rebate

**Special Rules:**
- If ICR < MCR: Full liquidation (same as normal mode)
- If MCR ≤ ICR < TCR: Offset only (no redistribution), collateral capped at MCR
- If ICR ≥ TCR: Not liquidatable

**Recovery Mode:** Activated when total collateral ratio < 150%

---

### Flash Loans

#### `flash_borrow<T>` (Collateral)
**Location:** `sources/buck.move:516`

**Signature:**
```move
public fun flash_borrow<T>(
    protocol: &mut BucketProtocol,
    amount: u64,
) -> (Balance<T>, BucketFlashReceipt<T>)
```

**Purpose:** Borrow collateral via flash loan (must be repaid in same transaction).

**Parameters:**
- `amount`: Amount to borrow

**Returns:** (Balance<T>, BucketFlashReceipt<T>) - borrowed funds and receipt

**Fee:** 0.5% of borrowed amount (min 1 unit)

---

#### `flash_repay<T>` (Collateral)
**Location:** `sources/buck.move:526`

**Signature:**
```move
public fun flash_repay<T>(
    protocol: &mut BucketProtocol,
    repayment: Balance<T>,
    recepit: BucketFlashReceipt<T>,
)
```

**Purpose:** Repay collateral flash loan.

**Parameters:**
- `repayment`: Balance including borrowed amount + fee
- `recepit`: Receipt from flash_borrow

**Requirements:** Must repay borrowed amount + fee

---

#### `flash_borrow_buck<T>` (BUCK from Tank)
**Location:** `sources/buck.move:540`

**Signature:**
```move
public fun flash_borrow_buck<T>(
    protocol: &mut BucketProtocol,
    amount: u64,
) -> (Balance<BUCK>, TankFlashReceipt<BUCK, T>)
```

**Purpose:** Borrow BUCK from stability pool via flash loan.

**Returns:** (Balance<BUCK>, TankFlashReceipt) - borrowed BUCK and receipt

**Fee:** 0.5% of borrowed amount

---

#### `flash_repay_buck<T>` (BUCK to Tank)
**Location:** `sources/buck.move:550`

**Signature:**
```move
public fun flash_repay_buck<T>(
    protocol: &mut BucketProtocol,
    repayment: Balance<BUCK>,
    recepit: TankFlashReceipt<BUCK, T>,
)
```

**Purpose:** Repay BUCK flash loan to tank.

---

### Flash Mint

#### `flash_mint`
**Location:** `sources/buck.move:800`

**Signature:**
```move
public fun flash_mint(
    protocol: &mut BucketProtocol,
    config: &mut FlashMintConfig,
    mint_amount: u64,
) -> (Balance<BUCK>, FlashMintReceipt)
```

**Purpose:** Mint BUCK temporarily via flash mint (uncollateralized, must be burned in same tx).

**Parameters:**
- `config`: FlashMintConfig object
- `mint_amount`: Amount to mint

**Returns:** (Balance<BUCK>, FlashMintReceipt)

**Requirements:**
- `total_amount` must not exceed `max_amount` in config
- Must be burned with `flash_burn` in same transaction

**Fee:** Configurable per FlashMintConfig

---

#### `flash_burn`
**Location:** `sources/buck.move:827`

**Signature:**
```move
public fun flash_burn(
    protocol: &mut BucketProtocol,
    config: &mut FlashMintConfig,
    repayment: Balance<BUCK>,
    receipt: FlashMintReceipt,
)
```

**Purpose:** Burn flash-minted BUCK and pay fee.

**Requirements:** Repayment must include mint_amount + fee

---

### Peg Stability Module (PSM)

#### `charge_reservoir<T>`
**Location:** `sources/buck.move:915`

**Signature:**
```move
public fun charge_reservoir<T>(
    protocol: &mut BucketProtocol,
    collateral: Balance<T>,
) -> Balance<BUCK>
```

**Purpose:** Deposit stablecoin collateral (e.g., USDC) into PSM to mint BUCK.

**Parameters:**
- `collateral`: Stablecoin to deposit

**Returns:** Balance<BUCK> minted (minus fee)

**Fee:** `charge_fee_rate` configured for the reservoir

**Conversion:** Uses configured `conversion_rate` (typically 1:1 for stablecoins)

---

#### `discharge_reservoir<T>`
**Location:** `sources/buck.move:924`

**Signature:**
```move
public fun discharge_reservoir<T>(
    protocol: &mut BucketProtocol,
    buck_input: Balance<BUCK>,
) -> Balance<T>
```

**Purpose:** Burn BUCK to withdraw collateral from PSM.

**Parameters:**
- `buck_input`: BUCK to burn

**Returns:** Balance<T> of collateral (minus fee)

**Fee:** `discharge_fee_rate` configured for the reservoir

**Requirements:** Reservoir must have sufficient collateral

---

#### `charge_reservoir_by_partner<T, P: drop>`
**Location:** `sources/buck.move:968`

**Signature:**
```move
public fun charge_reservoir_by_partner<T, P: drop>(
    protocol: &mut BucketProtocol,
    collateral: Balance<T>,
    _: P,
) -> Balance<BUCK>
```

**Purpose:** Charge reservoir with partner-specific fee rate.

**Parameters:**
- `P`: Partner protocol witness type for custom fee

**Benefits:** Partners can get custom (typically reduced) fee rates

---

#### `discharge_reservoir_by_partner<T, P: drop>`
**Location:** `sources/buck.move:978`

**Signature:**
```move
public fun discharge_reservoir_by_partner<T, P: drop>(
    protocol: &mut BucketProtocol,
    buck_input: Balance<BUCK>,
    _: P,
) -> Balance<T>
```

**Purpose:** Discharge reservoir with partner-specific fee rate.

---

### sBUCK (Staked BUCK)

#### `buck_to_sbuck`
**Location:** `sources/buck.move:1131`

**Signature:**
```move
public fun buck_to_sbuck(
    protocol: &mut BucketProtocol,
    flask: &mut Flask<BUCK>,
    clock: &Clock,
    input: Balance<BUCK>,
) -> Balance<SBUCK>
```

**Purpose:** Stake BUCK to receive interest-bearing sBUCK.

**Parameters:**
- `flask`: sBUCK vault
- `input`: BUCK to stake

**Returns:** Balance<SBUCK> representing staked position

**Benefits:** Earns interest from protocol fees

---

#### `sbuck_to_buck`
**Location:** `sources/buck.move:1142`

**Signature:**
```move
public fun sbuck_to_buck(
    protocol: &mut BucketProtocol,
    flask: &mut Flask<BUCK>,
    clock: &Clock,
    input: Balance<SBUCK>,
) -> Balance<BUCK>
```

**Purpose:** Unstake sBUCK to receive BUCK (with accrued interest).

**Parameters:**
- `input`: sBUCK to unstake

**Returns:** Balance<BUCK> including original stake + interest

---

#### `interest_amount`
**Location:** `sources/buck.move:1113`

**Signature:**
```move
public fun interest_amount(
    protocol: &BucketProtocol,
    flask: &Flask<BUCK>,
    clock: &Clock,
) -> u64
```

**Purpose:** Calculate pending interest to be distributed to sBUCK holders.

**Returns:** Amount of BUCK interest ready to collect

---

### Bottle Strap (Delegated Management)

#### `borrow_with_strap<T>`
**Location:** `sources/buck.move:1292`

**Signature:**
```move
public fun borrow_with_strap<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    strap: &BottleStrap<T>,
    clock: &Clock,
    collateral_input: Balance<T>,
    buck_output_amount: u64,
    insertion_place: Option<address>,
    ctx: &mut TxContext,
) -> Balance<BUCK>
```

**Purpose:** Borrow using a BottleStrap for delegated position management.

**Parameters:**
- `strap`: BottleStrap capability (position ownership proof)
- Other params same as `borrow`

**Use Case:** Smart contracts managing positions on behalf of users

**Fee:** Uses strap's custom fee_rate if set, otherwise standard rate

---

#### `withdraw_with_strap<T>`
**Location:** `sources/buck.move:1336`

**Signature:**
```move
public fun withdraw_with_strap<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    strap: &BottleStrap<T>,
    clock: &Clock,
    collateral_amount: u64,
    insertion_place: Option<address>,
) -> Balance<T>
```

**Purpose:** Withdraw collateral using strap.

---

#### `repay_with_strap<T>`
**Location:** `sources/buck.move:1351`

**Signature:**
```move
public fun repay_with_strap<T>(
    protocol: &mut BucketProtocol,
    strap: &BottleStrap<T>,
    buck_input: Balance<BUCK>,
    clock: &Clock,
) -> Balance<T>
```

**Purpose:** Repay debt using strap.

---

#### `withdraw_surplus_with_strap<T>`
**Location:** `sources/buck.move:1372`

**Signature:**
```move
public fun withdraw_surplus_with_strap<T>(
    protocol: &mut BucketProtocol,
    strap: &BottleStrap<T>,
) -> Balance<T>
```

**Purpose:** Withdraw surplus collateral from liquidated position using strap.

---

#### `deposit_surplus_with_strap<T>`
**Location:** `sources/buck.move:1566`

**Signature:**
```move
public fun deposit_surplus_with_strap<T>(
    protocol: &mut BucketProtocol,
    collateral: Balance<T>,
    strap: &BottleStrap<T>,
    ctx: &mut TxContext,
)
```

**Purpose:** Deposit collateral into surplus (for positions with 0 debt).

---

### Surplus Collateral

#### `withdraw_surplus_collateral<T>`
**Location:** `sources/buck.move:715`

**Signature:**
```move
public fun withdraw_surplus_collateral<T>(
    protocol: &mut BucketProtocol,
    ctx: &TxContext
) -> Balance<T>
```

**Purpose:** Withdraw surplus collateral remaining after liquidation.

**Use Case:** When position is liquidated with capped collateral seizure, remaining collateral can be claimed

---

### Pipe Operations (Cross-Protocol)

#### `output<T, R: drop>`
**Location:** `sources/buck.move:1517`

**Signature:**
```move
public fun output<T, R: drop>(
    protocol: &mut BucketProtocol,
    volume: u64,
) -> OutputCarrier<T, R>
```

**Purpose:** Output collateral to another protocol via pipe.

**Parameters:**
- `T`: Collateral type
- `R`: Receiving protocol witness
- `volume`: Amount to send

**Returns:** OutputCarrier hot potato

**Restrictions:** Cannot use for BUCK (use `output_buck` instead)

---

#### `input<T, R: drop>`
**Location:** `sources/buck.move:1528`

**Signature:**
```move
public fun input<T, R: drop>(
    protocol: &mut BucketProtocol,
    carrier: InputCarrier<T, R>,
)
```

**Purpose:** Receive collateral back from another protocol via pipe.

**Parameters:**
- `carrier`: InputCarrier hot potato from other protocol

---

#### `output_buck<R: drop>`
**Location:** `sources/buck.move:1539`

**Signature:**
```move
public fun output_buck<R: drop>(
    protocol: &mut BucketProtocol,
    volume: u64,
) -> OutputCarrier<BUCK, R>
```

**Purpose:** Output BUCK to another protocol (mints new BUCK).

**Effects:** Mints BUCK for cross-protocol use

---

#### `input_buck<R: drop>`
**Location:** `sources/buck.move:1548`

**Signature:**
```move
public fun input_buck<R: drop>(
    protocol: &mut BucketProtocol,
    carrier: InputCarrier<BUCK, R>,
)
```

**Purpose:** Receive BUCK back from another protocol (burns it).

**Effects:** Burns returned BUCK

---

### Tank Operations

#### `tank_withdraw<T>`
**Location:** `sources/buck.move:564`

**Signature:**
```move
public fun tank_withdraw<T>(
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    bkt_treasury: &mut BktTreasury,
    token: ContributorToken<BUCK, T>,
    ctx: &TxContext,
) -> (Balance<BUCK>, Balance<T>, Balance<BKT>)
```

**Purpose:** Withdraw from stability pool, claiming BUCK, liquidation gains, and BKT rewards.

**Parameters:**
- `token`: ContributorToken from deposit

**Returns:** (BUCK deposit + compounded, collateral gains, BKT rewards)

**Requirements:** No liquidatable positions in bucket

---

## Stability Pool (tank.move)

The Tank (Stability Pool) allows users to deposit BUCK to act as a liquidation buffer and earn liquidation gains + BKT rewards.

### Core Operations

#### `deposit<BUCK, T>`
**Location:** `sources/tank.move:235`

**Signature:**
```move
public fun deposit<BUCK, T>(
    tank: &mut Tank<BUCK, T>,
    deposit_input: Balance<BUCK>,
    ctx: &mut TxContext,
) -> ContributorToken<BUCK, T>
```

**Purpose:** Deposit BUCK into stability pool.

**Parameters:**
- `deposit_input`: BUCK to deposit (must be > 0)

**Returns:** ContributorToken<BUCK, T> representing the deposit

**Mechanism:**
- Records deposit amount, snapshots of P, S, G, epoch, and scale
- Tracks transaction digest to prevent same-tx deposit+withdraw

**Restrictions:** Cannot deposit 0

---

#### `claim<BUCK, T>`
**Location:** `sources/tank.move:383`

**Signature:**
```move
public fun claim<BUCK, T>(
    tank: &mut Tank<BUCK, T>,
    bkt_treasury: &mut BktTreasury,
    token: &mut ContributorToken<BUCK, T>,
    ctx: &TxContext,
) -> (Balance<T>, Balance<BKT>)
```

**Purpose:** Claim accumulated liquidation gains and BKT rewards without withdrawing deposit.

**Parameters:**
- `token`: ContributorToken reference (mutable)

**Returns:** (Balance<T> collateral gains, Balance<BKT> rewards)

**Effects:**
- Updates token snapshots to current values
- Recalculates deposit based on current P (compounded stake)

**BKT Reward Lock:** If deposit was made <7 epochs ago, BKT rewards are returned to treasury (anti-gaming measure)

---

#### `airdrop_collateral<BUCK, T>`
**Location:** `sources/tank.move:445`

**Signature:**
```move
public fun airdrop_collateral<BUCK, T>(
    tank: &mut Tank<BUCK, T>,
    collateral_input: Balance<T>
)
```

**Purpose:** Airdrop collateral directly into tank pool (for donations/rewards).

---

#### `airdrop_bkt<BUCK, T>`
**Location:** `sources/tank.move:449`

**Signature:**
```move
public fun airdrop_bkt<BUCK, T>(
    tank: &mut Tank<BUCK, T>,
    bkt_input: Balance<BKT>
)
```

**Purpose:** Airdrop BKT into tank pool (for additional rewards).

---

### View Functions

#### `get_reserve_balance<BUCK, T>`
**Location:** `sources/tank.move:453`

**Signature:**
```move
public fun get_reserve_balance<BUCK, T>(tank: &Tank<BUCK, T>) -> u64
```

**Purpose:** Get current BUCK balance in stability pool.

---

#### `get_bkt_pool_balance<BUCK, T>`
**Location:** `sources/tank.move:457`

**Signature:**
```move
public fun get_bkt_pool_balance<BUCK, T>(tank: &Tank<BUCK, T>) -> u64
```

**Purpose:** Get available BKT rewards.

---

#### `get_collateral_pool_balance<BUCK, T>`
**Location:** `sources/tank.move:461`

**Signature:**
```move
public fun get_collateral_pool_balance<BUCK, T>(tank: &Tank<BUCK, T>) -> u64
```

**Purpose:** Get accumulated collateral from liquidations.

---

#### `get_token_weight<BUCK, T>`
**Location:** `sources/tank.move:534`

**Signature:**
```move
public fun get_token_weight<BUCK, T>(
    tank: &Tank<BUCK, T>,
    token: &ContributorToken<BUCK, T>
) -> u64
```

**Purpose:** Calculate current compounded deposit value.

**Formula:** `deposit_amount * current_p / start_p` (adjusted for scale changes)

**Returns:** Current deposit value after liquidations

---

#### `get_bkt_reward_amount<BUCK, T>`
**Location:** `sources/tank.move:465`

**Signature:**
```move
public fun get_bkt_reward_amount<BUCK, T>(
    tank: &Tank<BUCK, T>,
    token: &ContributorToken<BUCK, T>
) -> u64
```

**Purpose:** Calculate pending BKT rewards.

**Returns:** Claimable BKT rewards

---

#### `get_collateral_reward_amount<BUCK, T>`
**Location:** `sources/tank.move:497`

**Signature:**
```move
public fun get_collateral_reward_amount<BUCK, T>(
    tank: &Tank<BUCK, T>,
    token: &ContributorToken<BUCK, T>
) -> u64
```

**Purpose:** Calculate pending collateral gains from liquidations.

**Returns:** Claimable collateral

---

#### `get_current_p<BUCK, T>`
**Location:** `sources/tank.move:600`

Returns current product P (tracks deposit depreciation from liquidations).

---

#### `get_current_scale<BUCK, T>`
**Location:** `sources/tank.move:604`

Returns current scale factor.

---

#### `get_current_epoch<BUCK, T>`
**Location:** `sources/tank.move:608`

Returns current epoch (incremented when tank is emptied).

---

#### `get_contributor_token_value<BUCK, T>`
**Location:** `sources/tank.move:634`

**Signature:**
```move
public fun get_contributor_token_value<BUCK, T>(
    token: &ContributorToken<BUCK, T>
) -> (u64, u64, u64, u64, u64, u64)
```

**Returns:** `(deposit_amount, start_p, start_s, start_g, start_epoch, start_scale)`

---

## Staking (well.move)

Wells allow users to stake BKT tokens to earn protocol fees.

### Staking Operations

#### `stake<T>`
**Location:** `sources/well.move:81`

**Signature:**
```move
public fun stake<T>(
    clock: &Clock,
    well: &mut Well<T>,
    bkt_input: Balance<BKT>,
    lock_time: u64,
    ctx: &mut TxContext,
) -> StakedBKT<T>
```

**Purpose:** Stake BKT tokens to earn fees from collateral type T.

**Parameters:**
- `bkt_input`: BKT to stake
- `lock_time`: Lock duration in milliseconds

**Returns:** StakedBKT<T> token representing the staked position

**Mechanism:**
- Calculates stake weight based on amount × lock time
- Longer locks = higher weight = more rewards
- Weight formula: `stake_amount * lock_time / max_lock_time`

**Lock Time:**
- Minimum: 7 days (604,800,000 ms)
- Maximum: 365 days (31,536,000,000 ms)

---

#### `unstake<T>`
**Location:** `sources/well.move:104`

**Signature:**
```move
public fun unstake<T>(
    clock: &Clock,
    well: &mut Well<T>,
    st_bkt: StakedBKT<T>,
) -> (Balance<BKT>, Balance<T>)
```

**Purpose:** Unstake BKT and claim rewards after lock period.

**Parameters:**
- `st_bkt`: StakedBKT token

**Returns:** (Balance<BKT> staked tokens, Balance<T> fee rewards)

**Requirements:** `current_time >= lock_until`

---

#### `force_unstake<T>`
**Location:** `sources/well.move:121`

**Signature:**
```move
public fun force_unstake<T>(
    clock: &Clock,
    well: &mut Well<T>,
    bkt_treasury: &mut BktTreasury,
    st_bkt: StakedBKT<T>,
) -> (Balance<BKT>, Balance<T>)
```

**Purpose:** Unstake before lock expiry (with penalty).

**Returns:** (Balance<BKT> remaining after penalty, Balance<T> rewards)

**Penalty Formula:**
```
penalty_weight = stake_amount * remaining_time / max_lock_time
penalty_amount = stake_amount * penalty_weight / stake_weight
```

**Penalty Destination:** Sent to BKT treasury

**Requirements:** `current_time < lock_until`

---

#### `claim<T>`
**Location:** `sources/well.move:146`

**Signature:**
```move
public fun claim<T>(
    well: &mut Well<T>,
    st_bkt: &mut StakedBKT<T>
) -> Balance<T>
```

**Purpose:** Claim accumulated rewards without unstaking.

**Returns:** Balance<T> of accumulated fee rewards

**Effects:** Resets reward snapshot to current value

---

### View Functions

#### `get_well_pool_balance<T>`
**Location:** `sources/well.move:157`

Returns total fees available for distribution.

---

#### `get_well_staked_balance<T>`
**Location:** `sources/well.move:161`

Returns total BKT staked.

---

#### `get_well_total_weight<T>`
**Location:** `sources/well.move:165`

Returns total stake weight across all stakers.

---

#### `get_well_reserve_balance<T>`
**Location:** `sources/well.move:169`

Returns reserve balance (1% of collected fees).

---

#### `get_token_stake_amount<T>`
**Location:** `sources/well.move:173`

Returns BKT amount in stake.

---

#### `get_token_stake_weight<T>`
**Location:** `sources/well.move:177`

Returns calculated stake weight.

---

#### `get_token_lock_until<T>`
**Location:** `sources/well.move:181`

Returns unlock timestamp.

---

#### `get_token_penalty_amount<T>`
**Location:** `sources/well.move:185`

**Signature:**
```move
public fun get_token_penalty_amount<T>(
    st_bkt: &StakedBKT<T>,
    current_time: u64
) -> u64
```

**Purpose:** Calculate penalty for early unstaking.

**Returns:** BKT penalty amount if unstaking now

---

#### `get_reward_amount<T>`
**Location:** `sources/well.move:194`

**Signature:**
```move
public fun get_reward_amount<T>(
    well: &Well<T>,
    st_bkt: &StakedBKT<T>
) -> u64
```

**Purpose:** Calculate claimable rewards.

**Formula:** `stake_weight * (current_s - start_s) / distribution_precision`

---

## Peg Stability Module (reservoir.move)

### View Functions

#### `charge_fee_rate<T>`
**Location:** `sources/reservoir.move:130`

Returns fee rate for depositing collateral (minting BUCK).

---

#### `discharge_fee_rate<T>`
**Location:** `sources/reservoir.move:134`

Returns fee rate for withdrawing collateral (burning BUCK).

---

#### `conversion_rate<T>`
**Location:** `sources/reservoir.move:138`

Returns conversion rate between collateral and BUCK.

---

#### `pool_balance<T>`
**Location:** `sources/reservoir.move:142`

Returns total collateral in PSM.

---

#### `is_partner<T, P: drop>`
**Location:** `sources/reservoir.move:146`

Check if protocol P has partner status.

---

#### `charge_fee_rate_for_partner<T, P: drop>`
**Location:** `sources/reservoir.move:157`

Returns custom charge fee rate for partner P (or default if not partner).

---

#### `discharge_fee_rate_for_partner<T, P: drop>`
**Location:** `sources/reservoir.move:170`

Returns custom discharge fee rate for partner P (or default if not partner).

---

## Cross-Protocol Pipes (pipe.move)

Pipes enable streaming assets between protocols.

### Pipe Operations

#### `destroy_output_carrier<T, R: drop>`
**Location:** `sources/pipe.move:77`

**Signature:**
```move
public fun destroy_output_carrier<T, R: drop>(
    _: R,
    carrier: OutputCarrier<T, R>,
) -> Balance<T>
```

**Purpose:** Receiving protocol unpacks OutputCarrier to get assets.

**Parameters:**
- `R`: Receiving protocol witness (proves authorization)
- `carrier`: OutputCarrier hot potato

**Returns:** Balance<T> of transferred assets

---

#### `input<T, R: drop>`
**Location:** `sources/pipe.move:87`

**Signature:**
```move
public fun input<T, R: drop>(
    _: R,
    content: Balance<T>,
) -> InputCarrier<T, R>
```

**Purpose:** Receiving protocol packages assets to return.

**Parameters:**
- `R`: Receiving protocol witness
- `content`: Assets to return

**Returns:** InputCarrier hot potato for source protocol

---

### View Functions

#### `output_volume<T, R: drop>`
**Location:** `sources/pipe.move:110`

Returns total output volume through pipe.

---

#### `output_carrier_volume<T, R: drop>`
**Location:** `sources/pipe.move:114`

Returns amount in OutputCarrier.

---

#### `input_carrier_volume<T, R: drop>`
**Location:** `sources/pipe.move:118`

Returns amount in InputCarrier.

---

## Position Management (strap.move)

### BottleStrap Operations

#### `new<T>`
**Location:** `sources/strap.move:19`

**Signature:**
```move
public fun new<T>(ctx: &mut TxContext) -> BottleStrap<T>
```

**Purpose:** Create a new BottleStrap for delegated position management.

**Returns:** BottleStrap<T> (key + store capabilities)

**Use Case:** Users can create straps to allow smart contracts to manage their positions

---

#### `fee_rate<T>`
**Location:** `sources/strap.move:26`

**Signature:**
```move
public fun fee_rate<T>(strap: &BottleStrap<T>) -> Option<u64>
```

**Purpose:** Get custom fee rate for strap (if set by admin).

**Returns:** `Some(fee_rate)` if custom rate, `None` if using standard rate

---

#### `get_address<T>`
**Location:** `sources/strap.move:30`

**Signature:**
```move
public fun get_address<T>(strap: &BottleStrap<T>) -> address
```

**Purpose:** Get the address associated with the strap (used as position owner).

**Returns:** Strap's address (derived from object ID)

---

## View Functions

### Protocol Level (buck.move)

#### `get_bottle_info_by_debtor<T>`
**Location:** `sources/buck.move:579`

**Signature:**
```move
public fun get_bottle_info_by_debtor<T>(
    protocol: &BucketProtocol,
    debtor: address
) -> (u64, u64)
```

**Returns:** `(collateral_amount, buck_debt)` including pending redistributions

---

#### `get_bottle_info_with_interest_by_debtor<T>`
**Location:** `sources/buck.move:584`

**Signature:**
```move
public fun get_bottle_info_with_interest_by_debtor<T>(
    protocol: &BucketProtocol,
    debtor: address,
    clock: &Clock,
) -> (u64, u64)
```

**Returns:** `(collateral_amount, buck_debt)` including accrued interest

---

#### `borrow_bucket<T>`
**Location:** `sources/buck.move:661`

Borrow immutable reference to Bucket<T>.

---

#### `borrow_well<T>`
**Location:** `sources/buck.move:675`

Borrow immutable reference to Well<T>.

---

#### `borrow_tank<T>`
**Location:** `sources/buck.move:689`

Borrow immutable reference to Tank<BUCK, T>.

---

#### `borrow_reservoir<T>`
**Location:** `sources/buck.move:884`

Borrow immutable reference to Reservoir<T>.

---

#### `borrow_pipe<T, R: drop>`
**Location:** `sources/buck.move:1503`

Borrow immutable reference to Pipe<T, R>.

---

#### `get_min_bottle_size`
**Location:** `sources/buck.move:703`

Returns minimum debt size for positions.

---

#### `package_version`
**Location:** `sources/buck.move:1425`

Returns current package version.

---

#### `is_buck<T>`
**Location:** `sources/buck.move:1557`

**Signature:**
```move
public fun is_buck<T>() -> bool
```

**Purpose:** Check if type T is BUCK.

---

### Bucket Level (bucket.move)

#### `bottle_exists<T>`
**Location:** `sources/bucket.move:450`

Check if position exists for address.

---

#### `get_bottle_info_by_debtor<T>`
**Location:** `sources/bucket.move:458`

Get position info (collateral, debt).

---

#### `get_bottle_info_with_interest_by_debtor<T>`
**Location:** `sources/bucket.move:472`

Get position info including interest.

---

#### `get_surplus_bottle_info_by_debtor<T>`
**Location:** `sources/bucket.move:482`

Get surplus collateral info.

---

#### `get_bucket_tcr<T>`
**Location:** `sources/bucket.move:522`

**Signature:**
```move
public fun get_bucket_tcr<T>(
    bucket: &Bucket<T>,
    oracle: &BucketOracle,
    clock: &Clock
) -> u64
```

**Purpose:** Get total collateral ratio for bucket.

**Returns:** TCR in basis points (e.g., 15000 = 150%)

---

#### `get_bottle_icr<T>`
**Location:** `sources/bucket.move:532`

**Signature:**
```move
public fun get_bottle_icr<T>(
    bucket: &Bucket<T>,
    oracle: &BucketOracle,
    clock: &Clock,
    debtor: address
) -> u64
```

**Purpose:** Get individual collateral ratio for position.

**Returns:** ICR in basis points

---

#### `is_liquidatable<T>`
**Location:** `sources/bucket.move:590`

Check if position is liquidatable.

---

#### `has_liquidatable_bottle<T>`
**Location:** `sources/bucket.move:599`

Check if any position in bucket is liquidatable.

---

#### `is_in_recovery_mode<T>`
**Location:** `sources/bucket.move:613`

Check if bucket is in recovery mode (TCR < recovery threshold).

---

#### `get_bucket_size<T>`
**Location:** `sources/bucket.move:582`

Returns number of active positions.

---

#### `get_collateral_vault_balance<T>`
**Location:** `sources/bucket.move:553`

Returns total collateral in bucket vault.

---

#### `get_minted_buck_amount<T>`
**Location:** `sources/bucket.move:557`

Returns total BUCK minted from bucket.

---

#### `get_bucket_debt<T>`
**Location:** `sources/bucket.move:563`

Returns total debt including pending interest.

---

#### `get_minimum_collateral_ratio<T>`
**Location:** `sources/bucket.move:660`

Returns MCR for the bucket.

---

#### `get_max_mint_amount<T>`
**Location:** `sources/bucket.move:664`

Returns maximum BUCK that can be minted (if capped).

---

#### `compute_base_rate<T>`
**Location:** `sources/bucket.move:668`

Calculate current base fee rate (decays over time).

---

#### `get_surplus_collateral_amount<T>`
**Location:** `sources/bucket.move:770`

Returns surplus collateral for address.

---

#### `get_bucket_pending_debt<T>`
**Location:** `sources/bucket.move:797`

Returns total pending debt from redistributions.

---

#### `get_bucket_pending_collateral<T>`
**Location:** `sources/bucket.move:801`

Returns total pending collateral from redistributions.

---

#### `get_total_collateral_balance<T>`
**Location:** `sources/bucket.move:903`

Returns total collateral (vault + output volume).

---

#### `prev_debtor<T>`
**Location:** `sources/bucket.move:805`

Get previous debtor in sorted list.

---

#### `next_debtor<T>`
**Location:** `sources/bucket.move:810`

Get next debtor in sorted list.

---

## Key Concepts

### Collateral Ratios
- **ICR (Individual Collateral Ratio):** `(collateral_value / debt) * 100`
- **TCR (Total Collateral Ratio):** `(total_collateral_value / total_debt) * 100`
- **MCR (Minimum Collateral Ratio):** Typically 110% - positions below this are liquidatable
- **Recovery Threshold:** Typically 150% - system enters recovery mode below this

### Recovery Mode
When TCR < recovery threshold (150%):
- Stricter liquidation rules
- Different collateral seizure caps
- Protects system from cascade liquidations

### Redemptions
- Allows burning BUCK for $1 worth of collateral
- Redeems against lowest ICR positions first
- Creates arbitrage opportunity when BUCK < $1
- Fee increases with volume to discourage large redemptions

### Stability Pool (Tank)
- Deposits absorb liquidated debt
- Depositors earn:
  - Liquidation collateral gains
  - BKT token rewards
- Compounding deposit mechanism using P (product) and S (sum)
- Scale factor prevents underflow
- Epoch tracks tank-emptying events

### Staking (Wells)
- Stake BKT to earn protocol fees
- Weight = `stake_amount * lock_time / max_lock_time`
- Longer locks = more rewards
- Penalty for early unstaking
- Separate wells per collateral type

### Flash Operations
- **Flash Loans:** Borrow collateral or BUCK, must repay in same tx with 0.5% fee
- **Flash Mints:** Mint BUCK without collateral, must burn in same tx with configurable fee
- All flash operations lock the resource during execution

### Bottle Straps
- NFT-like capability for delegated position management
- Allows smart contracts to manage user positions
- Can have custom fee rates
- Position ownership is strap's address

### Pipes
- Enable cross-protocol collateral/BUCK streaming
- Uses hot potato pattern (OutputCarrier/InputCarrier)
- Tracks output volume
- Requires witness type from receiving protocol
- Separate handling for BUCK (mints/burns) vs collateral (vault operations)

### Interest Rates
- Optional per bucket
- Accrues continuously
- Uses interest index for efficient calculation
- Formula: `debt = original_debt * current_index / start_index`
