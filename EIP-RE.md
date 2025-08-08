
# EIP: Native Reentrancy Lock Mechanism (LOCKCALL / UNLOCKCALL)

* **Author:** theboiledcorn (draft)


## Abstract

This EIP introduces two new EVM opcodes, `LOCKCALL` and `UNLOCKCALL`, which provide a native reentrancy lock mechanism enforced by the EVM. The mechanism supplies a per-contract, per-transaction execution lock that prevents reentrant external calls to the same contract address unless explicitly permitted. The opcodes are intended to reduce developer error, remove common storage-based guards, and standardize a VM-level defense against reentrancy.

## Motivation

Reentrancy remains one of the most impactful classes of smart-contract vulnerabilities. Current mitigations (developer-written `nonReentrant` modifiers, checks-effects-interactions, or library guards) rely on storage writes (`SSTORE`/`SLOAD`) and developer discipline, which:

* Adds gas cost,
* Can be omitted accidentally,
* Does not provide a single, auditable guarantee at the EVM layer.

A VM-native mechanism that enforces non-reentrancy for external calls reduces gas overhead, simplifies secure programming patterns, and makes reentrancy checks a consistent, auditable property of execution.

## Specification

### Overview

Add two new opcodes to the EVM:

* `LOCKCALL`: Executes an external call after setting a per-contract reentrancy lock. If the lock is already set for the calling contract, the opcode reverts with a standard error. Crucially, the lock **remains active** after the call returns, ensuring the rest of the function's execution is protected from reentrancy.

* `UNLOCKCALL`: Executes an external call after temporarily clearing the per-contract lock. The lock is immediately reset upon the call's return. This enables **controlled internal reentrancy patterns**, where a contract intentionally allows a reentrant path for the duration of a specific external call.

Both opcodes mirror the stack inputs/outputs of `CALL` (and analogously `DELEGATECALL`/`STATICCALL` variants). They set/clear the EVM execution-context lock flag for the calling contract address that initiates the opcode.


---

### Semantics (formalized)

#### Lock state model

* The EVM runtime maintains an in-memory map `lock_flag: Address -> Bool` valid for the current transaction and thread of execution.
* For every address, `lock_flag[address]` is initialized to `false` at the beginning of a transaction.
* `lock_flag` values are **transient** and do not persist to chain/state storage; they reset to `false` at transaction completion (whether commit or revert).

#### LOCKCALL

* **Gas:** `G_lock`, plus gas costs otherwise identical to the corresponding CALL variant.
* **Stack inputs:** identical to `CALL`:

  1. `gas`
  2. `to` (address)
  3. `value`
  4. `in_offset`
  5. `in_size`
  6. `out_offset`
  7. `out_size`
* **Stack outputs:** identical to `CALL`:

  1. `success` (0 or 1)
* **Execution steps:**

  1. Let `caller_addr` be the address of the executing contract (the one containing this opcode).
  2. If `lock_flag[caller_addr] == true`, then the opcode **reverts** with `REVERT("REENTRANCY_DETECTED")`.
  3. Otherwise:

     * Set `lock_flag[caller_addr] = true`.
     * Execute the external call semantics (as `CALL`, or corresponding `DELEGATECALL` / `STATICCALL` variant if implemented in multiple opcodes).
     * On return (success or revert), **leave `lock_flag[caller_addr] = true`**. Clearing will only occur via `UNLOCKCALL` or at transaction end.
  4. Push call return success flag onto the stack.

#### UNLOCKCALL
* **Gas:** `G_unlock`, plus gas costs otherwise identical to corresponding CALL variant.
* **Stack inputs/outputs:** identical to `LOCKCALL`.
* **Execution steps:**

  1. Let `caller_addr` be the address of the executing contract.
  2. Set `lock_flag[caller_addr] = false` (temporarily clear).
  3. Execute the external call semantics (as `CALL` variant).
  4. On return (success or revert), set `lock_flag[caller_addr] = true` (re-lock).
  5. Push call return success flag onto the stack.

> **Note:** `UNLOCKCALL` is explicitly intended to *temporarily* allow reentrant entry into the calling contract during the external call, to support legitimate internal recursion or nested control flows where the programmer intends reentrancy. Incorrect or careless use of `UNLOCKCALL` can re-introduce reentrancy risk and must be audited.

---

### Error model

* A `LOCKCALL` performed while `lock_flag[caller_addr] == true` *reverts* with a canonical revert reason (implementation may standardize a custom error selector). Suggested revert string: `"REENTRANCY_DETECTED"`.

---

### CALL variants

* Implementations should provide *variant opcodes* for `LOCKCALL`, `LOCKDELEGATECALL`, `LOCKSTATICCALL`, and similarly for `UNLOCKCALL` to match current EVM `CALL` family semantics.
* `LOCKCALL` and `UNLOCKCALL` semantics apply to whichever call-type variant is used (e.g., `LOCKDELEGATECALL` behaves like `DELEGATECALL` with lock semantics applied to the calling contract).

---

### Internal calls & jump semantics

* **Internal (intra-contract) function calls** that compile to jumps (not external CALL opcodes) are unaffected by these opcodes. The lock only influences behavior when the execution path involves external call opcodes that can re-enter the same contract address.
* If a contract uses `this.func()` (external call to self) that compiles to an external CALL variant, it will be subject to lock semantics.

---

## Rationale

* **Per-contract lock**: protecting at the contract-address granularity prevents "unguarded sibling" problems where one function forgets a guard and another function is protected.
* **VM-level enforcement**: moves the security primitive into the EVM so it cannot be bypassed by inline assembly mistakes, omitted patterns, or subtle developer errors.
* **Opt-in and composable**: compilers can choose to emit these opcodes only for functions annotated by the developer or for specific external calls.
* **UNLOCKCALL**: provides controlled flexibility for advanced patterns that require temporary reentrancy without permanently sacrificing the lock.

## Backwards Compatibility

* The default behavior of `CALL` family opcodes remains unchanged.
* Contracts compiled without emitting `LOCKCALL`/`UNLOCKCALL` are unaffected.
* Adoption is opt-in at compiler or developer discretion.


## Usage Examples

### 1) Simple withdraw (LOCKCALL)

```solidity
// Pseudocode — Solidity compiler emits LOCKCALL for the external transfer
function withdraw() external locked {
    uint256 amt = balances[msg.sender];
    require(amt > 0);
    (bool ok,) = msg.sender.call{value: amt}(""); // emitted as LOCKCALL
    require(ok, "Transfer failed");
    balances[msg.sender] = 0;
}
```

* If `msg.sender` attempts to reenter `withdraw` via a callback during the external call, the reentrant external call will revert with `REENTRANCY_DETECTED`.

### 2) Controlled recursion (UNLOCKCALL)

```solidity
// Pseudocode — compiler emits UNLOCKCALL for the external call
function nestedAction(uint n) external unlocked {
    if (n > 0) {
        this.nestedAction(n - 1); // compiled to external call (UNLOCKCALL)
    }
}
```

* Here, during the external call `lock_flag` is temporarily cleared, permitting the external call to reenter the contract address as intended. Caller must audit such usage.


## Test Cases (suggested)

1. **Simple reentrancy attempt** — caller uses `LOCKCALL` and callee tries to call back into the locked contract; expect revert on the callee’s callback.
2. **UNLOCKCALL reentry** — a caller uses `UNLOCKCALL` and callee successfully reenters caller’s function; expect success.
3. **Transaction boundary** — ensure `lock_flag` cleared after transaction completes (even on revert).
4. **Delegatecall interactions** — verify `LOCKDELEGATECALL` prevents reentrancy via delegatecall-based paths that would otherwise be exploitable.
5. **Composability** — ensure `LOCKCALL` and `UNLOCKCALL` in nested contexts produce predictable lock state transitions.

## Security Considerations

* **Primary benefit:** prevents accidental or malicious reentrancy for calls marked with `LOCKCALL`.
* **Misuse risk:** `UNLOCKCALL` re-introduces reentrancy windows and must be used sparingly and audited.
* **Denial-of-service:** Because locks are transient and per-transaction, they cannot be permanently set by a failed transaction; a busy contract cannot be locked permanently by external attackers.
* **Complex call chains:** implementers must carefully reason about sequences of LOCK/UNLOCK and nested calls; formal verification tools should be adapted to reason about the `lock_flag` state.
* **Cross-contract interplay:** `LOCKCALL` protects the calling contract address. It does not directly prevent other patterns (e.g., reentrancy into *other* contracts); developers must still follow secure composability practices.

## Rationale for design choices

* **Per-contract (address) lock** vs per-function: address-level locks prevent unprotected sibling entry points creating exploitable sequences. Per-function locks could be added later but are more prone to errors when developers add new functions.
* **Transient context state** (not stored to chain): avoids gas costs and state bloat; intended to be cheap and only last for the transaction execution context.
* **Explicit UNLOCKCALL**: provides flexibility and addresses legitimate advanced patterns where reentrancy is desired in a confined period.

## Implementation notes & path to adoption

1. **EVM client prototype:** implement in a test client or fork (e.g., a Go/EVM/evmone patch) for experimental testing.
3. **Solidity/Vyper compiler integration:** add attributes/modifiers that cause compiler to emit LOCKCALL/UNLOCKCALL opcodes for external calls in annotated functions.
4. **Formal verification / static analysis:** extend tools (e.g., Slither, MythX) to understand lock semantics.


## Backwards compatibility & migration

* No breaking changes for existing bytecode.
* Developers can adopt by recompiling with compilers that emit the new opcodes.
* Because this is an EVM-level change, it requires consensus rollout (hard fork) to become available on a chain.

## Drawbacks & Alternatives

* **Drawback:** changing the EVM opcodes requires consensus and careful vetting and could introduce subtle interactions with other VM features.
* **Alternative:** keep current developer-side patterns (nonReentrant storage guards). These are sufficient but more error-prone and costly.

## Copyright

This EIP is released into the public domain under MIT.
