# Generalised Plasma

This outline takes a deposit-transfer-withdraw contract for example, but will
(TODO) try to model the concepts in a general way.

## Contract Structure

### Mainchain Contract

This section is a bit abstract. The how-to sections of deposit and withdraw are
concrete examples of the definitions in this section.

1. `Subchain: stack<Block>`

A `Block` contains metadata of the block, most importantly the state merkle
root. Other information includes the consumption of the InTray entries and
produced of OutTray entries (see below).

2. `InTray: list<InTrayEntry>`

`InTray` is a list of entries produced during executing an free external method
on the mainchain contract. When an entry is produced, e.g. a `pendingDepositEntry`
produced during execution of `deposit` method, will be appended to the end of the list.

```
struct InTrayEntry {
  // ... data fields

  //--- Metadata: ---
  blockNumber uint64  // the mainchain block number at which it is produced

  consumedOnMainchain bool  // whether it has been consumed by a free external method

  // The block number and tx index at which this entry is consumed on the subchain
  // (0, 0) means never been consumed on the sidechain.
  consumedOnSidechainAtTx (uint64, uint64)

  // ... other constraints of consuming this entry like block range, caller address, etc.
}
```

A produced `InTrayEntry` can be consumed either by the sidechain or by a free external
method on the mainchain.

The sidechain must process the in tray entries one-by-one in order. For each entry, the
operator can choose consume it or skip it. An entry already consumed by a free external
method must be skipped, i.e. cannot be consumed again.

3. `OutTray: list<OutTrayEntry>`

`OutTray` is a list of entries produced from contract execution on the sidechain.
Each submitted `Block` contains the `OutTrayEntries` produced in the Block.

A produced `OutTrayEntry` can only be consumed by the free external methods on the
mainchain. For example, a `pendingDepositEntry` can be consumed by method `withdraw`.

Newly produced `OutTrayEntry` must wait for a challenge period before they can be
consumed. A successfull challenge against the block producing the entry (or an earlier
block) occurs, the `OutTrayEntry` will rollbacked together with the blocks.

```
struct OutTrayEntry {
  // ... data fields

  // Whether it has been consumed.
  consumed bool

  // The mainchain block number at which this entry is produced.
  producedOnMainchainAtBlock uint64

  // The subchain block number and tx index at which this entry is produced.
  producedOnSidechainAtTx (uint64, uint64)
}
```

### Subchain

TODO


## How to make a deposit?

#### Phase 1 - Make the deposit

Alice call the `deposit` method of the contract on the mainchain. The fund transfer
is successful, an `pendingDepositEntry` with the deposit information (user address,
asset type, amount) will be added to the `InTray` of the contract. Say the
`pendingDepositEntry` has a index of 100 in the `InTray`.

- Phase 2 (Case A - User cancels the deposit)

Alice changes her mind can want to take the fund back. She can call the `cancelDeposit`
method on the mainchain, which will check that the `pendingDepositEntry` has not been
consumed, and any other contraint marked in the entry (on the current block number, the
caller identity, etc.). If all checks pass, transfer the fund back to Alice and mark
the entry as consumed on the mainchain. Done.

#### Phase 2 (Case B - Operator rejects the deposit by skipping it)

We assume that currently `nextInTrayEntryToProcess = 100`, and the operator will submit
a block containing only a single tx processing `InTrayEntry` 100. In general a subchain
block may contain multiple txs and can be a mix of `InTrayEntry` processing txs and other
kinds of txs.

If the operator decides not to accept (i.e. reject) the deposit. The operator will submit
a block like below:

```
Block {
  blockNumber: 1234
  stateMerkleRoot: <the same to the stateMerkleRoot of the last block>
  numProcessedInTrayEntries: 1
  consumedInTrayEntryIndexes: []  // empty list
}
```

By "sumitting the block" we mean calling the `submitBlock` method with the block. The
`submitBlock` will push the block to the `Subchain` (a stack state), and
`nextInTrayEntryToProcess += block.numProcessedInTrayEntries`.

#### Phase 2 (Case C - Operator accepts the deposit to the subchain)

Similar to Case B, but the operator decides to accept the deposit. The block to submit
becomes:

```
Block {
  blockNumber: 1234
  stateMerkleRoot: <the stateMerkleRoot of after adding the deposit to the target account>
  numProcessedInTrayEntries: 1
  consumedInTrayEntryIndexes: [100]
}
```

The `submitBlock` method will, in addition to that of Case B, check that `InTrayEntry` 100
has not been consumed, i.e.
`!entry.consumedOnMainchain && entry.consumedOnSidechainAtTx == (0, 0)`.

If true, updated `entry.consumedOnSidechainAtTx` to (1234, 1).
Note that at this point Alice can still take the deposit back by canceling it.

#### Phase 3 - Challenge

If the the new `stateMerkleRoot` turns out to be incorrect, anybody can challenge about it.
The argument required to call the `challenge` method:

  1) The block number and the index of the tx that you want to challenge.

  2) If the tx consumes an InTrayEntry (which is true in this example), the entry index.

  3) The state merkle root before (`root0`) and after (`root1`) the challenged tx is
     executed, and the input data of tx `txInput` to be challenged. All with the respective
     merkle proofs.

  4) The merkle proof of the storage data that will be referenced when executing the tx.


The `challenge` method will verify of argument 2) that the specified entry is indeed
consumed by the tx specified in 1) by checking `entry.consumedOnSidechainAtBlock`. It will
verify the merkle proof in 3) as well.

Then `challenge` method then will execute the `txInput` based on `root0` and merkle proofs
in 4) to produce the reference result state `root1'`. Note that it might be too costly to
calculate the merkle root. We can pinpoint where state1 is different to state1' to reduce
the amount of computation (to be investigated).

It the challenge is successfull, the `challenge` method will rollback the subchain by
decreasing `lastSubchainBlockNumber` and `nextInTrayEntryToProcess`, which are `uint64`
state variables of the mainchain contract.

Afterwards the blocks in the `subchain` beyond the new `lastSubchainBlockNumber` will be
considered deleted (soft deleted), and any InTrayEntry wil `consumedOnSidechainAtBlock`
beyond this block will be considered unconsumed.

## How to make a withdrawal?

#### Phase 1 - Generate the OutTrayEntry

The user send a tx to the sidechain, calling the `withdraw` method.

The operator will produce and submit a block confirming this tx. Again, here we assume
the block contains only this tx for simplicity. Actually it may contain multiple txs.
The block will be like

```
Block {
  blockNumber: 5678
  stateMerkleRoot: <the stateMerkleRoot of after executing the withdraws>
  producedOutTrayEntries: [  (1 /*txIndex*/, withdrawEntry)  ]
}
```

The `submitBlock` will generate `outTrayEntries` based on the block data and the current
mainchain states.

#### Phase 2 - Challenge

If it turns out that a block will not produce the OutTray entries as it declares (missing,
extra, wrong entries), anyone can challenge about it.

The argument required to call the `challenge` method:

  1) The block number and the index of the tx that you want to challenge. The tx is the
     one producing the missing, extra or wrong entry.

  2) Similar to the deposit case, `root0` and `txInput` with the respective merkle proofs.

  3) The merkle proof of the storage data that will be referenced when executing the tx.

The `challenge` method will execute the tx, and produce an reference entry `e` (`e = null`
means no entry is produced) and the index of `e` in the OutTray. Note that it will require
that `root0` contains `nextOutTrayEntryIndex` in order to get the index of `e`. With this
index the `challenge` method can locate the entry in the OutTray to check against.

  a) If the challenger is claiming that no entry should be produced, the `challenge`
     method will verify that `e` is null, and in the OutTray there is an (extra) entry
     produced by the challenged tx.

  b) If it is claiming that an wrong entry was produced, the `challenge` method will
     compare `e` against the challenged tx.

  c) If it is claiming that `e` is a missing entry, the `challenge` method will verify
     that.

**Known limitations:**
  - In the discussion above, we are assuming that each tx can produce at most one output
    entry. It should be not too hard to extend this.

If the challenge is successful, the block (and any blocks come after) will be rollbacked,
and `lastSubchainBlockNumber` will be decreased accordingly. OutTray entries produced by
a block beyond the `lastSubchainBlockNumber` will be considered non-existing.

#### Phase 3 - Transfer the withdrawn fund out

After the challenge period (measured by count of mainchain block), the user can call free
external method `takeWithdraw(outTrayEntryIndex)` on the mainchain to consume the withdraw
entry. The withdraw entry may contain constraints on who can consume it as well.

#### Phase 0 - Ensure a valid subchain tx will be confirmed within a bounded time

What if the operator refuse (or delay too much) to confirm a withdraw tx on the sidechain?

The mainchain contract has a `pendingTxTray`. If the subchain is unresponsive, the user can
send the subchain tx to the `pendingTxTray` on the mainchain (of course, needs to wrap it
in a mainchain tx calling a `addPendingTx` method). The age of a tx in the `pendingTxTray`
is the number of blocks that it has been stay on the mainchain (e.g. confirmation times).

Once the age of a subchain tx has exceeded a threshold, anyone can produce and submit a
subchain block containing it, i.e. play the role of the operator. This kind of user
produced blocks are subject to challenge as well. In this way, we can make sure a (valid)
pending subchain tx can get confirmed in a bounded time.

**Question: How to avoid spamming?**

We can penalize invalid tx makers. Should we penalize the one who put it on the
`pendingTxTray` or the one submit a subchain block containing it, or both?
