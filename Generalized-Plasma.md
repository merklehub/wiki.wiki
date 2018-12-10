# Generalized Plasma

## tl;dr

This outline take basic ERC-20 contract for example, but will (TODO) try to
model the concepts in a general way.

## How to make a deposit?

## How to make a withdrawal?

## How to make transactions on sidechain:

## How to exit from sidechain:

## How to challenge a exit:
- Anyone on side chain can initiate a challenge?
- What does a typical Merkle Proof look like?

## Faults and Mitigations (sad paths)
- Block Withholding
- Faulty Exits
- Invalid child block


### Resources & Prior works:
- [Why is EVM-on-Plasma hard?](https://medium.com/@kelvinfichter/why-is-evm-on-plasma-hard-bf2d99c48df7)
- [Why Smart Contracts are NOT feasible on Plasma](https://ethresear.ch/t/why-smart-contracts-are-not-feasible-on-plasma/2598)
- [Plasma EVM 2.0: state-enforceable construction](https://ethresear.ch/t/plasma-evm-2-0-state-enforceable-construction/3025)
- [Plasma Leap - a State-Enabled Computing Model for Plasma](https://ethresear.ch/t/plasma-leap-a-state-enabled-computing-model-for-plasma/3539)
- [Introducing TxVM, the transaction virtual machine](https://blog.chain.com/introducing-txvm-the-transaction-virtual-machine-5e4c9ef1478f)
- [TxVM Slides](https://cyber.stanford.edu/sites/default/files/txvm_stanford_jan24.pdf)
- [Plasma - MVP to General Computation](https://parseclabs.org/files/plasma-computation.pdf)
- [EIP: EXECTX](https://github.com/ethereum/EIPs/issues/726)
`Note: interesting how both TxVM and ParsecLabs are inspired by UTXO models`
- [solEVM-enforcer](https://github.com/leapdao/solEVM-enforcer)
- [Data Availability problem in implementing Plasma design](https://medium.com/onther-tech/data-availability-problem-in-implementing-plasma-design-6e23df1a147f)
- [A note on data availability and erasure coding](https://github.com/ethereum/research/wiki/A-note-on-data-availability-and-erasure-coding)
- [Fraud Proofs: Maximising Light Client Security and Scaling Blockchains with Dishonest](https://arxiv.org/pdf/1809.09044.pdf)
