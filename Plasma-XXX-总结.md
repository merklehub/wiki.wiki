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

Scripts use cases:
<sig> <pubKey> OP_DUP OP_HASH160 <pubKeyHash?> OP_EQUALVERIFY OP_CHECKSIG
- "Redeem a previous Tx by signing with correct pubkey(the 'condition')"

2. No assumption about DA problem (NO merklehub like third party)
