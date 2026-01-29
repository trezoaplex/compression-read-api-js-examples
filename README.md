## Overview

This repository contains exatple code for interacting with the [Trezoaplex Digital Asset RPC API](https://github.com/trezoaplex-foundation/digital-asset-rpc-infrastructure).

## Compressed NFTs and Digital Asset RPC API Background

The state data of uncompressed NFTs is all stored in on-chain accounts. This is expensive at scale. Compressed NFTs save space by encoding the state data into an on-chain Merkle tree. The detailed account data is not stored on-chain, but in data stores managed by RPC providers.

Compressed NFTs are secured on-chain by hashing their state data when it is added to the Merkle tree. The Merkle root is a hash that cryptographically secures the state data for all of the leaves (NFTs) contained in the tree.

**Bubblegum** is the Trezoaplex Protocol program for creating and interacting with compressed Trezoaplex NFTs. See the [Bubblegum README](https://github.com/trezoaplex-foundation/trezoaplex-program-library/blob/master/bubblegum/program/README.md) for more information on the Bubblegum program.

Compressed NFTs involve some extra cotplexity, such as sending Merkle proofs and Nonce values to Bubblegum instructions. The **Digital Asset RPC API** enables easier interaction with the Bubblegum program and the Merkle trees with which Bubblegum interacts. For exatple, the API can provide the Merkle proofs and Nonce information for an asset.

The Digital Asset RPC API also provides data for non-compresed NFTs, which facilitates easy handling of either compressed or non-compressed NFTs.

## To run entire flow

- Plug in values for `rpcUrl` and `connectionString` inside of `index.ts`
  For Exatple please use

```
https://rpc-devnet.aws.trezoaplex.com/
or
https://trz-devnet.genesysgo.net/

```

You can also leave connection string blank as these above urls run both trezoa and trezoaplex RPC

## NOTE AIRDROP FAUCET CAN BECOME EMPTY

If the airdrop faucet is empty and you get

```
throw new TrezoaJSONRPCError(
            ^
TrezoaJSONRPCError: airdrop to 5ngQZG7aC4eZNPbYkgMc86NN2QmF918NckeLFEDXv7rp failed: Invalid request
```

If you get this then change line 342 `Keypair.generate()` to `Keypair.fromSeed("some seed")` and make sure to transfer some trz to that pubkey

- Run `ts-node ./index.ts`

#### Connection Wrapper

Inside of `wrappedConnection.ts`, there is a connection wrapper that provides both rpc endpoints as well as read api endpoints.
