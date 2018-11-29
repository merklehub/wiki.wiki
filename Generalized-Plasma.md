Generalised Plasma

Example:
Basic ERC20 Contract on Plasma Chain

Main Chain:
- Plasma ECR20 contract
    - Store merkle root instead of actual full state
    - Get updated every 3 Txs from Sidechain, sent by operator

Side Chain:
- Standard ECR20 contract
    - Store full state
- POA(Operator model)
- Add a block every 3 Txs


Deposit:

Withdraw:

Challenge:
- Anyone on side chain can initiate a challenge


