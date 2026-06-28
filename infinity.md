Abstract
--------

This BIP proposes a consensus rule update to implement a strict circular economy within the Bitcoin network, keeping the 21 million maximum supply limit permanently intact.

An expiration limit is introduced for Unspent Transaction Outputs (UTXOs). UTXOs that exceed a maximum age threshold of `MAX_UTXO_AGE` (e.g., 1,048,576 blocks) will be deemed invalid for spending and pruned from the nodes' active Chainstate database. The nominal value of these expired satoshis will not be injected into immediate block rewards. Instead, they will be reintroduced into the pending emission reserve, dynamically extending the duration of halving epochs to guarantee a perpetual block subsidy without adding inflation.

Motivation
----------

The proposal solves four critical long-term problems in Bitcoin's architecture:

1.  Long-term Security Budget: As the block subsidy approaches zero, network security will rely entirely on the fee market. If fees are insufficient, the hashrate will drop, compromising the network. Proposed alternative solutions like "tail emission" violate the immutable social contract of the 21 million BTC cap.
    
2.  Chainstate Bloat & Unspendable Dust: Full nodes must keep the entire UTXO set in RAM to validate transactions. Millions of permanently lost bitcoins (destroyed private keys) and economically unspendable "dust" (UTXOs with a value lower than the fee required to move them) generate "zombie" UTXOs that permanently penalize node hardware requirements, threatening decentralization.
    
3.  Permanent Capital Loss: A significant percentage of the total Bitcoin supply is permanently inaccessible. This dead capital provides no liquidity or security to the network.
    
4.  Quantum Vulnerability: Millions of dormant early-era Bitcoins rely on outdated cryptographic standards (like P2PK, where the public key is already exposed). These act as a permanent honey-pot for future quantum computers capable of breaking ECDSA.
    

Specification
-------------

Implementation requires a Hard Fork introducing the following consensus rules:

### 1. UTXO Expiration Threshold

A constant `MAX_UTXO_AGE = 1048576` ($2^{20}$ blocks, approx. 20 years at 10 min/block) is defined. For any transaction $Tx$ in the current block $H_{current}$, if the transaction attempts to spend a $UTXO_{origin}$ mined in block $H_{origin}$, the network will enforce the following condition:

-   If `H_{current} - H_{origin} > MAX_UTXO_AGE`, the transaction is rejected, and any block containing it is considered invalid.
    

### 2. Chainstate Pruning

Upon mining block $H$, nodes will scan the UTXO set in memory. Any UTXO where $H_{origin} == H - MAX_UTXO_AGE$ will be pruned from the active Chainstate database, freeing RAM.

### 3. Recycled Capital Accounting

The satoshi value of all UTXOs pruned in block $H$ is added to a global consensus variable named `Recycled_Pool`. This variable will be tracked in the block header or deterministically calculated by all full nodes.

### 4. Dynamic Halving Epochs

Currently, subsidy epochs last strictly 210,000 blocks. This proposal modifies the emission schedule. The `Recycled_Pool` is used to fund "extra blocks" in the current epoch.

-   Let $S$ be the current block subsidy (e.g., 3.125 BTC).
    
-   If `Recycled_Pool >= S`, one additional block is added to the current epoch before the next halving occurs, and $S$ is subtracted from the `Recycled_Pool`.
    
-   Effect: The halving block is no longer static (e.g., block 1,050,000) but is dynamically delayed to accommodate the mining of recycled satoshis, stretching the emission over time.
    

Rationale
---------

### Perpetual Stability at Infinity

The current Bitcoin economic model ultimately reduces emission to zero, shifting entirely to a fee-dependent security model. This end-state introduces unpredictable and potentially undesirable behaviors (e.g., chain instability, erratic hashrate, fee sniping). Under this proposal, the model reaches a perfectly stable equilibrium at infinity. Even in the highly improbable scenario that the very last satoshi is mined, human error, lost keys, and dust accumulation guarantee that UTXOs will continually expire. This perpetual decay acts as an eternal fuel source, continuously restoring block subsidies via the `Recycled_Pool`. The network transitions from a finite issuance curve to an eternal, self-sustaining circular economy with guaranteed mining incentives forever.

### Why extend the halving instead of inflating the current reward?

Adding expired satoshis directly to the current block reward (Coinbase) would create unpredictable short-term emission and inflation spikes, disrupting the market. Extending the mining epoch ensures that emission remains predictable, flat, and deflationary, asymptotically delaying the date the last satoshi is mined.

### Dust Eradication

The network currently suffers from the continuous accumulation of "dust" (UTXOs that cost more in fees to spend than their actual nominal value). Because it is economically irrational to move them, they clutter the Chainstate database permanently. Under this proposal, dust UTXOs will naturally reach the `MAX_UTXO_AGE` limit without requiring user intervention. Upon expiration, they will be pruned from the active node memory, and their micro-values will be automatically aggregated into the `Recycled_Pool`. This elegantly consolidates millions of fragmented, unspendable outputs into a unified block subsidy, turning permanent dead weight into a productive security budget.

### Financial Entropy and the Fee Market

This proposal shifts the responsibility of capital preservation to the owner, aligning with Bitcoin's ethos of individual sovereignty. To prevent expiration, users must perform a self-transfer, paying the mining fee.

-   Active management: Fosters on-chain activity, injecting liquidity into the fee market and sustaining miners in the present.
    
-   Passive management (Automation): Automated systems or trusts (e.g., Smart Contracts, Watchtowers) designed to autonomously renew UTXOs will be subject to financial entropy. Each renewal cycle will consume a portion of the funds to pay network fees and infrastructure costs. Without new capital injection, the fund will mathematically bleed until reaching the Dust Limit. Once reached, the network will reject the automation, and the remainder will expire and be recycled. The network always reclaims the energy.
    

### Cryptographic Agility and Quantum Defense

This mechanism inherently protects the network against future cryptographic vulnerabilities, such as the advent of quantum computers breaking ECDSA cryptography. By enforcing a maximum UTXO age, users are forced to periodically move their funds. When a quantum-resistant signature scheme is deployed on the network, users will naturally migrate their wealth to quantum-secure addresses during their mandatory renewal cycle. Abandoned UTXOs will safely expire and be recycled by the protocol instead of remaining as a permanent, exploitable honey-pot for quantum attackers.

### Tech Upgrade Incentive (Garbage Collection)

Requiring users to periodically renew their UTXOs forces a progressive migration from obsolete address formats (e.g., Legacy P2PKH) to the most modern and efficient standards supported by the network (e.g., SegWit, Taproot). This improves privacy, reduces transaction vByte weight (lowering fees for the user), and allows the network to organically clean up long-term technical debt.

Relationship to Existing Proposals (BIPs)
-----------------------------------------

This unified consensus rule elegantly addresses issues that are currently being tackled through multiple independent and often controversial proposals:

-   Complements BIP 42 (A finite monetary supply): While BIP 42 mathematically guaranteed the upper limit of 21 million, this proposal guarantees the economic viability of sustaining the network as the emission approaches zero, keeping the strict cap intact.
    
-   Resolves BIP 361 (Post Quantum Migration): Instead of planning controversial soft forks to sunset legacy signatures vulnerable to quantum attacks, this proposal naturally drains those attack vectors through the systematic expiration of inactive capital.
    
-   Resolves BIP 451 (Dust UTXO Disposal Protocol): Eliminates the need for voluntary, application-layer protocols for users to dispose of dust. The network consensus automatically recycles the database.
    

Backwards Compatibility
-----------------------

This change is not backwards compatible. It requires a Hard Fork. All full nodes and miners must upgrade their software. Legacy nodes would see transactions valid under their rules rejected by the upgraded network, and would fail to correctly calculate the dynamic halving blocks. Due to the magnitude of the social and technical change, it requires overwhelming community consensus.

Security Considerations
-----------------------

-   Chain Reorganization Vectors (Reorgs): The deterministic expiration calculation based on block height is robust against chain reorganizations. In the event of a reorg, the UTXO state mathematically reverts to its corresponding block height.
    
-   Centralization Risk: Positive impact. By pruning millions of inactive UTXOs and unspendable dust, the Chainstate size is drastically reduced, lowering the hardware requirements to run a full node and bolstering network decentralization.
