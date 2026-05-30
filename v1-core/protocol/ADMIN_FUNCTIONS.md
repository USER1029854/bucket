# Admin Functions Documentation - Bucket Protocol CDP

This document details all functions that require admin capabilities (`buck::AdminCap` or `bkt::BktAdminCap`) in the Bucket Protocol CDP smart contract.

## Table of Contents
- [buck::AdminCap Functions](#buckadmincap-functions)  
  Object ID: `0xfa5775562f1df8b70ac72e07138d74c93f0398bf54803283f6beb75781d44979`
- [bkt::BktAdminCap Functions](#bktbktadmincap-functions)  
  Object ID: `0x99a8a71bbf8b533b2aae8dd6b7e0d0b0c7995b2b58db343671b36e294a6f0af1`

Both owned by `0x169451f78c5f099a57b0126902a7e61a0c9dace2a8e40caa16168e874d0f0156`  

Multisig config (threshold 3)
- `0xbb7e63ea8820707968c5c9879c5e3a8ac6ffe59337c7e307490089b8c6caf6ef` (weight 1)
- `0xd3d254db2917ed89ecbcdc8039138a946733b937b8716ffc7aa3ce18c64cc26e` (weight 1)
- `0x0c87f96e5b09faebc286a2180e977003313c4467a9e95bbc3b6c5c6d711f67ae` (weight 1)

---

## buck::AdminCap Functions

### 1. Bucket Creation & Configuration

#### `create_bucket<T>`
**Location:** `sources/buck.move:593`

**Signature:**
```move
public entry fun create_bucket<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    min_collateral_ratio: u64,
    recovery_mode_threshold: u64,
    collateral_decimal: u8,
    max_mint_amount: Option<u64>,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a new collateral bucket for a specific token type T.

**Parameters:**
- `min_collateral_ratio`: Minimum collateral ratio required (e.g., 110 = 110%)
- `recovery_mode_threshold`: Threshold for recovery mode (e.g., 150 = 150%)
- `collateral_decimal`: Decimal places of the collateral token
- `max_mint_amount`: Optional cap on maximum BUCK that can be minted

**Effects:**
- Creates a new Bucket, Well, and Tank for collateral type T
- Stores them as dynamic object fields on the protocol

---

#### `create_bucket_with_interest_table<T>`
**Location:** `sources/buck.move:1179`

**Signature:**
```move
public fun create_bucket_with_interest_table<T>(
    cap: &AdminCap,
    protocol: &mut BucketProtocol,
    min_collateral_ratio: u64,
    recovery_mode_threshold: u64,
    collateral_decimal: u8,
    max_mint_amount: Option<u64>,
    clock: &Clock,
    interest_rate: u256,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a new bucket with interest rate functionality enabled.

**Parameters:** Same as `create_bucket` plus:
- `clock`: Clock object for timestamp
- `interest_rate`: Initial interest rate in basis points (e.g., 400 = 4%)

**Effects:**
- Creates bucket with interest tracking
- Adds pending record and interest table
- Sets initial interest rate

---

#### `update_max_mint_amount<T>`
**Location:** `sources/buck.move:622`

**Signature:**
```move
public entry fun update_max_mint_amount<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    max_mint_amount: Option<u64>,
)
```

**Purpose:** Updates the maximum amount of BUCK that can be minted for a specific collateral type.

**Parameters:**
- `max_mint_amount`: New maximum mint cap (None = no limit)

**Effects:**
- Updates bucket's max_mint_amount field
- Emits param_updated event

---

#### `update_min_bottle_size`
**Location:** `sources/buck.move:639`

**Signature:**
```move
public entry fun update_min_bottle_size(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    min_bottle_size: u64,
)
```

**Purpose:** Updates the minimum debt size for a position (bottle).

**Parameters:**
- `min_bottle_size`: Minimum BUCK debt amount required

**Effects:**
- Updates protocol's min_bottle_size field
- Emits param_updated event

---

#### `update_protocol_version`
**Location:** `sources/buck.move:650`

**Signature:**
```move
public entry fun update_protocol_version(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    version: u64,
)
```

**Purpose:** Updates the protocol version number (for upgrades).

**Parameters:**
- `version`: New version number

**Effects:**
- Updates protocol.version field
- Emits param_updated event

---

#### `update_liquidation_config<T>`
**Location:** `sources/buck.move:1392`

**Signature:**
```move
public fun update_liquidation_config<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    oracle: &BucketOracle,
    clock: &Clock,
    min_collateral_ratio: u64,
    recovery_mode_threshold: u64,
)
```

**Purpose:** Updates liquidation parameters for a specific collateral type.

**Parameters:**
- `oracle`: Price oracle reference
- `clock`: Clock object
- `min_collateral_ratio`: New minimum collateral ratio
- `recovery_mode_threshold`: New recovery mode threshold

**Safety:** Asserts that no bottles become liquidatable after the change (ECannotChangeLiquidationConfig)

**Effects:**
- Updates bucket liquidation configuration
- Emits param_updated events

---

### 2. Flash Mint Configuration

#### `create_flash_mint_config_to`
**Location:** `sources/buck.move:753`

**Signature:**
```move
public fun create_flash_mint_config_to(
    _: &AdminCap,
    fee_rate: u64,
    max_amount: u64,
    to: address,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a flash mint configuration object and transfers it to an address.

**Parameters:**
- `fee_rate`: Fee rate for flash mints (in fee_precision units)
- `max_amount`: Maximum amount that can be flash minted
- `to`: Recipient address

**Effects:**
- Creates FlashMintConfig object
- Transfers to specified address

---

#### `share_flash_mint_config`
**Location:** `sources/buck.move:769`

**Signature:**
```move
public fun share_flash_mint_config(
    _: &AdminCap,
    fee_rate: u64,
    max_amount: u64,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a shared flash mint configuration object.

**Parameters:**
- `fee_rate`: Fee rate for flash mints
- `max_amount`: Maximum flash mint amount

**Effects:**
- Creates FlashMintConfig object
- Makes it a shared object

---

#### `update_flash_mint_config`
**Location:** `sources/buck.move:784`

**Signature:**
```move
public fun update_flash_mint_config(
    _: &AdminCap,
    config: &mut FlashMintConfig,
    fee_rate: u64,
    max_amount: u64,
)
```

**Purpose:** Updates an existing flash mint configuration.

**Parameters:**
- `config`: FlashMintConfig to update
- `fee_rate`: New fee rate
- `max_amount`: New maximum amount

**Effects:**
- Updates config fee_rate and max_amount
- Emits param_updated events

---

### 3. Reservoir (PSM) Configuration

#### `create_reservoir<T>`
**Location:** `sources/buck.move:862`

**Signature:**
```move
public fun create_reservoir<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    conversion_rate: u64,
    charge_fee_rate: u64,
    discharge_fee_rate: u64,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a Peg Stability Module (PSM) reservoir for a specific token.

**Parameters:**
- `conversion_rate`: Exchange rate for the asset
- `charge_fee_rate`: Fee for depositing into reservoir (minting BUCK)
- `discharge_fee_rate`: Fee for withdrawing from reservoir (burning BUCK)

**Effects:**
- Creates Reservoir<T> as dynamic object field
- Creates Well<T> if it doesn't exist

---

#### `update_reservoir_fee_rate<T>`
**Location:** `sources/buck.move:898`

**Signature:**
```move
public fun update_reservoir_fee_rate<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    charge_fee_rate: u64,
    discharge_fee_rate: u64,
)
```

**Purpose:** Updates reservoir fee rates.

**Parameters:**
- `charge_fee_rate`: New charge fee rate
- `discharge_fee_rate`: New discharge fee rate

**Effects:**
- Updates reservoir fee configuration
- Emits param_updated events

---

#### `create_no_fee_permission_to`
**Location:** `sources/buck.move:949`

**Signature:**
```move
public fun create_no_fee_permission_to(
    _: &AdminCap,
    recipient: address,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a NoFeePermission capability for fee-free reservoir operations.

**Parameters:**
- `recipient`: Address to receive the permission

**Effects:**
- Creates NoFeePermission object
- Transfers to recipient

---

#### `set_reservoir_partner<T, P: drop>`
**Location:** `sources/buck.move:958`

**Signature:**
```move
public fun set_reservoir_partner<T, P: drop>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    charge_fee_rate: u64,
    discharge_fee_rate: u64,
)
```

**Purpose:** Sets custom fee rates for a partner protocol P.

**Parameters:**
- `charge_fee_rate`: Custom charge fee rate for partner
- `discharge_fee_rate`: Custom discharge fee rate for partner

**Effects:**
- Adds partner-specific fee configuration to reservoir

---

### 4. BKT Token Distribution

#### `release_bkt<T>`
**Location:** `sources/buck.move:611`

**Signature:**
```move
public entry fun release_bkt<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    bkt_teasury: &mut BktTreasury,
    bkt_reward_amount: u64,
)
```

**Purpose:** Releases BKT rewards to a specific collateral tank for stakers.

**Parameters:**
- `bkt_teasury`: BktTreasury reference
- `bkt_reward_amount`: Amount of BKT to distribute

**Effects:**
- Withdraws BKT from treasury
- Deposits into Tank<BUCK, T> for distribution

---

### 5. Interest Rate Management

#### `add_interest_table_to_bucket<T>`
**Location:** `sources/buck.move:1196`

**Signature:**
```move
public fun add_interest_table_to_bucket<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    clock: &Clock,
    ctx: &mut TxContext,
)
```

**Purpose:** Adds interest tracking capability to an existing bucket.

**Parameters:**
- `clock`: Clock reference for timestamp

**Effects:**
- Adds InterestTable as dynamic object field to bucket

---

#### `set_interest_rate<T>`
**Location:** `sources/buck.move:1206`

**Signature:**
```move
public fun set_interest_rate<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    new_interest_rate_apr: u256,
    clock: &Clock,
)
```

**Purpose:** Sets the annual interest rate for a bucket.

**Parameters:**
- `new_interest_rate_apr`: APR in basis points (e.g., 400 = 4%)
- `clock`: Clock reference

**Validation:** Rate must be <= 10000 (100%)

**Effects:**
- Updates interest rate in interest table
- Emits param_updated event

---

#### `init_bottle_current_interest_index<T>`
**Location:** `sources/buck.move:1228`

**Signature:**
```move
public fun init_bottle_current_interest_index<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    debtor: address,
    ctx: &mut TxContext,
)
```

**Purpose:** Initializes interest index for a specific bottle (position) at current index.

**Parameters:**
- `debtor`: Address of the position owner

**Effects:**
- Adds interest index to bottle using current active index

---

#### `init_bottle_interest_index<T>`
**Location:** `sources/buck.move:1240`

**Signature:**
```move
public fun init_bottle_interest_index<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    debtor: address,
    interest_index: u256,
    ctx: &mut TxContext,
)
```

**Purpose:** Initializes interest index for a bottle with a specific value.

**Parameters:**
- `debtor`: Address of the position owner
- `interest_index`: Custom interest index value

**Validation:** interest_index must be >= active interest index (EInterestIndexShouldLargeThanCurrent)

**Effects:**
- Adds custom interest index to bottle

---

### 6. Pending Record Management

#### `add_pending_record_to_bucket<T>`
**Location:** `sources/buck.move:1253`

**Signature:**
```move
public fun add_pending_record_to_bucket<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    ctx: &mut TxContext,
)
```

**Purpose:** Adds pending record tracking for redistribution to a bucket.

**Effects:**
- Adds PendingRecord as dynamic object field if it doesn't exist

---

#### `adjust_pending_record<T>`
**Location:** `sources/buck.move:1262`

**Signature:**
```move
public fun adjust_pending_record<T>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
)
```

**Purpose:** Recalculates and adjusts pending collateral and debt amounts.

**Process:**
- Iterates through all bottles
- Sums pending collateral and debt
- Updates bucket's pending record

**Effects:**
- Updates bucket_pending_debt and bucket_pending_collateral

---

### 7. sBUCK Management

#### `set_sbuck_rate`
**Location:** `sources/buck.move:1089`

**Signature:**
```move
public fun set_sbuck_rate(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    flask: &mut Flask<BUCK>,
    clock: &Clock,
    interest_rate: u64,
    ctx: &mut TxContext,
)
```

**Purpose:** Sets the interest rate for sBUCK (staked BUCK).

**Parameters:**
- `flask`: Flask<BUCK> reference (sBUCK vault)
- `clock`: Clock reference
- `interest_rate`: Interest rate in basis points (e.g., 400 = 4%)

**Effects:**
- Creates or updates SBuckEmission
- Collects accrued interest before rate change
- Sets new rate

---

### 8. Bottle Strap Management

#### `new_strap_with_fee_rate_to<T>`
**Location:** `sources/buck.move:1382`

**Signature:**
```move
public fun new_strap_with_fee_rate_to<T>(
    _: &AdminCap,
    fee_rate: u64,
    to: address,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a BottleStrap with custom fee rate for delegated position management.

**Parameters:**
- `fee_rate`: Custom borrowing fee rate
- `to`: Recipient address

**Effects:**
- Creates BottleStrap<T> with custom fee rate
- Transfers to recipient

---

### 9. Testing & Versioning

#### `add_test_version`
**Location:** `sources/buck.move:1427`

**Signature:**
```move
public fun add_test_version(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    version: u64,
    ctx: &mut TxContext,
)
```

**Purpose:** Adds a test version for testing upgrades.

**Parameters:**
- `version`: Test version number

**Effects:**
- Adds TestVersion as dynamic object field

---

#### `remove_test_version`
**Location:** `sources/buck.move:1441`

**Signature:**
```move
public fun remove_test_version(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
)
```

**Purpose:** Removes test version and updates protocol version.

**Effects:**
- Removes TestVersion dynamic field
- Updates protocol.version to test version value

---

### 10. Pipe Management

#### `create_pipe<T, R: drop>`
**Location:** `sources/buck.move:1478`

**Signature:**
```move
public fun create_pipe<T, R: drop>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
    ctx: &mut TxContext,
)
```

**Purpose:** Creates a Pipe for cross-protocol collateral/asset streaming.

**Parameters:**
- `T`: Asset type
- `R`: Receiving protocol witness type

**Effects:**
- Creates Pipe<T, R> as dynamic object field

---

#### `destroy_pipe<T, R: drop>`
**Location:** `sources/buck.move:1488`

**Signature:**
```move
public fun destroy_pipe<T, R: drop>(
    _: &AdminCap,
    protocol: &mut BucketProtocol,
)
```

**Purpose:** Destroys an existing pipe.

**Effects:**
- Removes and destroys Pipe<T, R>
- Special handling for BUCK pipes

---

## bkt::BktAdminCap Functions

### 1. BKT Treasury Management

#### `withdraw_treasury`
**Location:** `sources/bkt.move:76`

**Signature:**
```move
public fun withdraw_treasury(
    _: &BktAdminCap,
    bkt_treasury: &mut BktTreasury,
    amount: u64,
) -> Balance<BKT>
```

**Purpose:** Withdraws BKT from the ecosystem allocation.

**Parameters:**
- `bkt_treasury`: BktTreasury reference
- `amount`: Amount to withdraw

**Returns:** Balance<BKT>

**Effects:**
- Withdraws from eco_part balance

---

#### `withdraw_treasury_to`
**Location:** `sources/bkt.move:84`

**Signature:**
```move
entry fun withdraw_treasury_to(
    cap: &BktAdminCap,
    bkt_treasury: &mut BktTreasury,
    amount: u64,
    recipient: address,
    ctx: &mut TxContext,
)
```

**Purpose:** Entry function to withdraw BKT and send to recipient.

**Parameters:**
- `amount`: Amount to withdraw
- `recipient`: Recipient address

**Effects:**
- Withdraws BKT from treasury
- Transfers coin to recipient

---

### 2. Well Reserve Management

#### `withdraw_reserve<T>` (in well.move)
**Location:** `sources/well.move:198`

**Signature:**
```move
public fun withdraw_reserve<T>(
    _ : &BktAdminCap,
    well: &mut Well<T>
) -> Balance<T>
```

**Purpose:** Withdraws accumulated reserve from a Well.

**Parameters:**
- `well`: Well reference

**Returns:** Balance<T> (entire reserve amount)

**Effects:**
- Withdraws all funds from well.reserve
- Reserve is 1% of fees collected
