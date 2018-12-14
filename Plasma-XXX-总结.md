- [ ] Plasma MVP
- [ ] More Viable Plasma
- [ ] Plasma Cash
- [ ] Plasma XT
- [ ] Plasma Debit
- [ ] Plasma Snapp
- [ ] Plasma Prime
- [ ] Plasmabits
- [ ] Plasma EVM 2.0
- [x] Plasma Leap

## Plasma Leap
1. Based on Plasma MVP
  - MVP: Single Operator(PoA), UTXOs
  - Plasma Leap adds constraints to Smart Contract on Plasma Sidechains: "Spending Condition" + "Storage Token"(special ERC72 NFTs) inspired by [Pay 2 Scripthash in Bitcoin](https://www.youtube.com/watch?v=ci1jFDRPoCw)

  - Bitcoin Scripts
    - No "world state", self-contained, not turing complete
    - Scripts use cases: Signature Check, MULTISIGN, Pay-to-Script-Hash, proof-of-burn(OP_RETURN)
    - "Signature Check: Redeem a previous Tx by signing with correct pubkey(the 'condition')"
      - first, sender send transaction with a script; then, receiver redeem the coin by meeting certain conditions
      - `<receiver_sig> <receiver_pubKey> | OP_DUP OP_HASH160 <pubKeyHash?> OP_EQUALVERIFY OP_CHECKSIG`
    - Pay-to-Script-Hash: "sender specify a hash of the redemption script", receiver will:1. provide script that match the hash, 2. the script would get executed.

2. No assumption about DA problem (NO merklehub like the third party)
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
    - Notarize the youngest block? `Knowing the youngest available block would make the first exit game in the example feasible. This could be done with a bonded set of notaries that vote on the availability of blocks using crypto-economic aggregate signatures. (Note: This is out of the scope of Plasma, more similar in design to sharding.) The security assumptions of funds held in smart contracts would not be the same as for other UTXO’s on the Plasma chain. While funds held directly would be as secure as on the main network, contract funds would only be secured up to the deposit size of the notaries.`
    - write all contract as zkSNARKS-circuit? (Zihan could explain? )

4. Examples:

**Spending Conditions**
```solidity
contract SpendingCondition {
    using Reflectable for address;
    uint256 constant nonce = 1234;    // nonce, so that signatures can not be replayed
    address constant spenderAddr = 0xF3beAC30C498D9E26865F34fCAa57dBB935b0D74;

    function fulfil(bytes32 _r, bytes32 _s, uint8 _v,      // signature
        address _tokenAddr,                               // inputs
        address[] _receivers, uint256[] _amounts) public {  // outputs
        require(_receivers.length == _amounts.length);
        
        // check signature
        address signer = ecrecover(bytes32(ripemd160(address(this).bytecode())), _v, _r, _s);
        require(signer == spenderAddr);
        
        // do transfer
        ERC20Basic token = ERC20Basic(_tokenAddr);
        for (uint i = 0; i < _receivers.length; i++) {
            token.transfer(_receivers[i], _amounts[i]);
        }
    }
}
```

```solidity
contract StorageToken is ERC721Token, StorageTokenInterface {
  PatriciaTree tree;
  mapping(uint256 => bytes32) data;

  function read(uint256 _tokenId) public view returns (bytes32) {
    return data[_tokenId];
  }

  function verify(
    uint256 _tokenId,     // the token holding the storage root
    bytes _key,           // key used to do lookup in storage trie
    bytes _value,         // value expected to be returned
    uint _branchMask,     // position of value in trie
    bytes32[] _siblings   // proof of inclusion
  ) public view returns (bool) {
    require(exists(_tokenId));
    return tree.verifyProof(data[_tokenId], _key, _value, _branchMask, _siblings);
  }

  function write(uint256 _tokenId, bytes32 _newRoot) public {
    require(msg.sender == ownerOf(_tokenId));
    data[_tokenId] = _newRoot;
  }
}
```

**Resources:**
- [solEVM] https://sourcegraph.com/github.com/leapdao/solEVM-enforcer
Similar Ideas to use UTXOs construct to make smart contract state self-contained with clear isolation:
- [TxVM Slides](https://cyber.stanford.edu/sites/default/files/txvm_stanford_jan24.pdf)
- [Plasma - MVP to General Computation](https://parseclabs.org/files/plasma-computation.pdf)

**Remarks:** Complete "drop-in replacement" of smart contract on the side chain is not possible. We could strive to make it as simple as possible. The same principle applies to generalized state channel.

