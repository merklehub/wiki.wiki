- [ ] Plasma MVP
- [ ] More Viable Plasma
- [ ] Plasma Cash
- [ ] Plasma XT
- [ ] Plasma Debit
- [ ] Plasma Snapp
- [ ] Plasma Prime
- [ ] Plasmabits
- [ ] Plasma EVM 2.0
- [ ] Plasma Leap

## Plasma Leap
1. Based on Plasma MVP
  - MVP: Single Operator(PoA), UTXOs
  - Plasma Leap adds constraints to Smart Contract on Plasma Sidechains: "Spending Condition" + "Storage Token" inspired by [Pay 2 Scripthash in Bitcoin](https://www.youtube.com/watch?v=ci1jFDRPoCw)

  - Bitcoin Scripts
    - No "world state", self-contained, not turing complete
    - Scripts use cases: Signature Check, MULTISIGN, Pay-to-Script-Hash, proof-of-burn(OP_RETURN)
    - "Signature Check: Redeem a previous Tx by signing with correct pubkey(the 'condition')"
      - first, sender send transaction with a script; then, receiver redeem the coin by meeting certain conditions
      - `<receiver_sig> <receiver_pubKey> | OP_DUP OP_HASH160 <pubKeyHash?> OP_EQUALVERIFY OP_CHECKSIG`
    - Pay-to-Script-Hash: "sender specify a hash of the redemption script", receiver will:1. provide script that match the hash, 2. the script would get executed.

2. No assumption about DA problem (NO merklehub like third party)
  - [Why is EVM-on-Plasma hard?](https://medium.com/@kelvinfichter/why-is-evm-on-plasma-hard-bf2d99c48df7)
  - [Why Smart Contracts are NOT feasible on Plasma](https://ethresear.ch/t/why-smart-contracts-are-not-feasible-on-plasma/2598)
    - "efficient exit game that works for all smart contracts is tricky"
    - Hard to answer:
      - What specific "state" is being exited? A variable, coin, token?
      - Who owns or who has the authority to initiate an exit? (eg. multisig wallet)
      - How to challenge an exit? would an irrelevant state change, make my exit invalid?
      - How to validate a Tx? how to "EXECTX"

3. Motivation:
  - workaround the challenges of Exit/Challenge, in the context of ambiguous ownership of state in a smart contract
  - **Tradeoffs are necessary** to make smart contract state self-contained one way or another (plasma within plasma?):
    - Drop state completely? like bitcoin
    - Drop custody? All contract would be 0x DEX
    - 

Similar Ideas to use UTXOs construct to make smart contract state self-contained with clear isolation:
- [TxVM Slides](https://cyber.stanford.edu/sites/default/files/txvm_stanford_jan24.pdf)
- [Plasma - MVP to General Computation](https://parseclabs.org/files/plasma-computation.pdf)

