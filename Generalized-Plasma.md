# Generalized Plasma

## tl;dr

This outline take basic ERC-20 contract for example, but will (TODO) try to
model the concepts in a general way.

## How to make deposit?

The mainchain contract has a state of the set of pending deposit.
When a user call the `deposit` function of the contract on the mainchain,
an entry of the deposit information will the added to the set.

The deposit entry has the block number at which this deposit is made, the
last block number that it can be confirmed by the sidechain operator - after
this block the deposit can be taken back by the deposit maker.


## Generalization

The deposit entry can be generalized as "edge entry". The external facing
methods and mainchain-sidechain crossing methods like `deposit`, `confirmDeposit`,
`refundDeposit`, `withdraw`, `sendWithdrawn` (transfer an confirmed withdrawal
out of the mainchain contract) are called "edge methods". Formally, edge methods
are those who produce edge entries (e.g. `deposit`, `withdraw`) and those who
consumes edge entries (e.g. `confirmDeposit`, `refundDeposit`, `sendWithdrawn`).

When an edge method producing an edge entry, it will specify which methods may
consume this entry and the conditions.

TODO:
1. Separate in-entries and out-entries.

In-entries are those produced during executing an method on the mainchain.
Out-entries are those produced during executing an method on the sidechain.

Consuming an out-entry has a hard-coded condition - it must wait for 48h (the dispute period)
of blocks before it can be consumed. If the sidechain block producing an out-entry
is rollbacked due to a dispute, the out-entry will be deleted as well (think of
truncating the out-entry list upto the new top block number).

Rollbacking sidechain blocks may cause consumed in-entries become unconsumed again (think
of reverting `lastConsumedInEntryIndex` in the mainchain contract).

## How to make transactions on sidechain:

## How to exit from sidechain:

## How to challenge a exit:
- Anyone on side chain can initiate a challenge?
- What does a typical Merkle Proof look like?

### Resources & Prior works:
- [Why is EVM-on-Plasma hard?](https://medium.com/@kelvinfichter/why-is-evm-on-plasma-hard-bf2d99c48df7)
- [Plasma EVM 2.0: state-enforceable construction](https://ethresear.ch/t/plasma-evm-2-0-state-enforceable-construction/3025)
- [Plasma Leap - a State-Enabled Computing Model for Plasma](https://ethresear.ch/t/plasma-leap-a-state-enabled-computing-model-for-plasma/3539)
- [Introducing TxVM, the transaction virtual machine](https://blog.chain.com/introducing-txvm-the-transaction-virtual-machine-5e4c9ef1478f)
- [TxVM Slides](https://cyber.stanford.edu/sites/default/files/txvm_stanford_jan24.pdf)
- [Plasma - MVP to General Computation](https://parseclabs.org/files/plasma-computation.pdf)
- [EIP: EXECTX](https://github.com/ethereum/EIPs/issues/726)

`Note: interesting how both TxVM and ParsecLabs are inspired by UTXO models`
