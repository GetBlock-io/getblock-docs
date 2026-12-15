---
description: >-
  Complete list of JSON-RPC methods available through the GetBlock Flop
  endpoint.
---

# method availability - Flop

The complete set of JSON-RPC methods served on the GetBlock FLOP endpoint, as returned by `rpc_methods` (128 methods). Methods marked _documented_ have a full reference page; _subscription_ methods run over the WebSocket interface; _node-operator / local_ methods are exposed but intended for local node administration, not application use; _teardown_ methods cancel an active subscription or operation.

## system

| Method                         | Availability                                                         |
| ------------------------------ | -------------------------------------------------------------------- |
| system\_accountNextIndex       | [documented](/broken/pages/865895c2f3a2e16f061bd7f2f82efd47f0a3e3d5) |
| system\_addLogFilter           | node-operator / local (unsafe)                                       |
| system\_addReservedPeer        | node-operator / local (unsafe)                                       |
| system\_chain                  | [documented](/broken/pages/88f0463374456c3a6bf835559d9d6e33beeb6b90) |
| system\_chainType              | [documented](/broken/pages/69ecf241a5462fd8faf965805736ba70268e4778) |
| system\_dryRun                 | node-operator / local (unsafe)                                       |
| system\_dryRunAt               | node-operator / local (unsafe)                                       |
| system\_health                 | [documented](/broken/pages/bfd5c251f829b35e1e5e0882bade0b473703536a) |
| system\_localListenAddresses   | node-operator / local (unsafe)                                       |
| system\_localPeerId            | node-operator / local (unsafe)                                       |
| system\_name                   | [documented](/broken/pages/e9238d01622ea8e48bf4a7b701f91a601df54d4f) |
| system\_nodeRoles              | [documented](/broken/pages/758685c73339192e08eff53f606c024a3d8f170c) |
| system\_peers                  | available                                                            |
| system\_properties             | [documented](/broken/pages/158f70800b569fd347a842a014f19fde40a5697d) |
| system\_removeReservedPeer     | node-operator / local (unsafe)                                       |
| system\_reservedPeers          | node-operator / local (unsafe)                                       |
| system\_resetLogFilter         | node-operator / local (unsafe)                                       |
| system\_syncState              | [documented](/broken/pages/09bdc0b433c1db6bd31fd4199c8ea2516a2051d3) |
| system\_unstable\_networkState | node-operator / local (unsafe)                                       |
| system\_version                | [documented](/broken/pages/3d916d4e17f013119e95d0aa6afb8291fc46c323) |

## chain

| Method                           | Availability                                                                        |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| chain\_getBlock                  | [documented](/broken/pages/d4f4c8e0f2517ecc48e5a30fea7ec6080186f25a)                |
| chain\_getBlockHash              | [documented](/broken/pages/7ed4556a2ab937205f554bfa89b7fb05602eb897)                |
| chain\_getFinalisedHead          | available                                                                           |
| chain\_getFinalizedHead          | [documented](/broken/pages/fb523f13926bb6cdb860272ec840be418053924e)                |
| chain\_getHead                   | available                                                                           |
| chain\_getHeader                 | [documented](/broken/pages/c71f2890f028758bbd70187d99dd0abc6e9548a4)                |
| chain\_getRuntimeVersion         | [documented](/broken/pages/80349a2762ea2d943ef72f669b6ad6c2c89e5e09)                |
| chain\_subscribeAllHeads         | [documented](/broken/pages/28615263cea604adffcef6d74e8a4bfb6cce2fcf) · subscription |
| chain\_subscribeFinalisedHeads   | subscription (WebSocket)                                                            |
| chain\_subscribeFinalizedHeads   | [documented](/broken/pages/0d458609d1dc5df0b146127ba4e7cf95fa0e5892) · subscription |
| chain\_subscribeNewHead          | subscription (WebSocket)                                                            |
| chain\_subscribeNewHeads         | [documented](/broken/pages/b4127e32ba8063ac0fb270ee23230a4bfdb961f2) · subscription |
| chain\_subscribeRuntimeVersion   | [documented](/broken/pages/94fc8472ff6598a343c8538280b6932c7b94d62a) · subscription |
| chain\_unsubscribeAllHeads       | subscription teardown                                                               |
| chain\_unsubscribeFinalisedHeads | subscription teardown                                                               |
| chain\_unsubscribeFinalizedHeads | subscription teardown                                                               |
| chain\_unsubscribeNewHead        | subscription teardown                                                               |
| chain\_unsubscribeNewHeads       | subscription teardown                                                               |
| chain\_unsubscribeRuntimeVersion | subscription teardown                                                               |

## chainSpec

| Method                     | Availability                                                         |
| -------------------------- | -------------------------------------------------------------------- |
| chainSpec\_v1\_chainName   | [documented](/broken/pages/e09722729420ea32ce0af63d4bbd871e8cc95ce6) |
| chainSpec\_v1\_genesisHash | [documented](/broken/pages/3d671b066f1e418d77558d3c212edc942008e3fb) |
| chainSpec\_v1\_properties  | [documented](/broken/pages/ff11a0e51d2d3f274a4aecb4328af028de96bc9f) |

## chainHead

| Method                       | Availability             |
| ---------------------------- | ------------------------ |
| chainHead\_v1\_body          | available                |
| chainHead\_v1\_call          | available                |
| chainHead\_v1\_continue      | available                |
| chainHead\_v1\_follow        | subscription (WebSocket) |
| chainHead\_v1\_header        | available                |
| chainHead\_v1\_stopOperation | subscription teardown    |
| chainHead\_v1\_storage       | available                |
| chainHead\_v1\_unfollow      | subscription teardown    |
| chainHead\_v1\_unpin         | subscription teardown    |

## archive

| Method                                    | Availability                                                         |
| ----------------------------------------- | -------------------------------------------------------------------- |
| archive\_v1\_body                         | [documented](/broken/pages/425b903ee74a75b6c8975c819893cdc35968a587) |
| archive\_v1\_call                         | available                                                            |
| archive\_v1\_finalizedHeight              | [documented](/broken/pages/b2e75aeeaebdfd483bc940d780ca7585301bdef1) |
| archive\_v1\_genesisHash                  | [documented](/broken/pages/3e7aadf1cb72a38412c9d1ba3b4928e4b35b8580) |
| archive\_v1\_hashByHeight                 | [documented](/broken/pages/4cc803dd94ef0a0e9c6e4fb20324e230065037db) |
| archive\_v1\_header                       | [documented](/broken/pages/8933b4291fe5df259652f25a10a200ea3bcf5ba4) |
| archive\_v1\_stopStorage                  | subscription teardown                                                |
| archive\_v1\_storage                      | available                                                            |
| archive\_v1\_storageDiff                  | available                                                            |
| archive\_v1\_storageDiff\_stopStorageDiff | subscription teardown                                                |

## state

| Method                           | Availability                                                                        |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| state\_call                      | [documented](/broken/pages/96d3b72ddb20fd227f7e0ef277f697b78c055563)                |
| state\_callAt                    | available                                                                           |
| state\_getChildReadProof         | available                                                                           |
| state\_getKeys                   | [documented](/broken/pages/1dd44e081a2ebf9f4114841925abc70e82813ea6)                |
| state\_getKeysPaged              | [documented](/broken/pages/7feb9f6256d290868beb91e104b297b2b491eb2a)                |
| state\_getKeysPagedAt            | available                                                                           |
| state\_getMetadata               | [documented](/broken/pages/9acb0bc68237509d72f4cd3a21c9e5516d03146d)                |
| state\_getPairs                  | available                                                                           |
| state\_getReadProof              | [documented](/broken/pages/f2cfb75643e5e67f7e37c317a0357dbfd8bf8ed6)                |
| state\_getRuntimeVersion         | [documented](/broken/pages/2c028f067106d81a25352a3161b5fc83de67986f)                |
| state\_getStorage                | [documented](/broken/pages/53b7dd3fa91f2408908a4dc7ace0e42381014159)                |
| state\_getStorageAt              | available                                                                           |
| state\_getStorageHash            | [documented](/broken/pages/7906bab12a3c7c5ec289fdf154a944cffda57c22)                |
| state\_getStorageHashAt          | available                                                                           |
| state\_getStorageSize            | available                                                                           |
| state\_getStorageSizeAt          | available                                                                           |
| state\_queryStorage              | available                                                                           |
| state\_queryStorageAt            | [documented](/broken/pages/38ea588e3fac967afca6ba6a7d08ce8c5635a0c7)                |
| state\_subscribeRuntimeVersion   | subscription (WebSocket)                                                            |
| state\_subscribeStorage          | [documented](/broken/pages/f98ddee4c1e5e1bb3f4e78e78d5881831927cdcb) · subscription |
| state\_traceBlock                | available                                                                           |
| state\_trieMigrationStatus       | available                                                                           |
| state\_unsubscribeRuntimeVersion | subscription teardown                                                               |
| state\_unsubscribeStorage        | subscription teardown                                                               |

## childstate

| Method                        | Availability                                                         |
| ----------------------------- | -------------------------------------------------------------------- |
| childstate\_getKeys           | available                                                            |
| childstate\_getKeysPaged      | available                                                            |
| childstate\_getKeysPagedAt    | available                                                            |
| childstate\_getStorage        | [documented](/broken/pages/57236e1879488ecf65aee1946f1050eb8e102c7d) |
| childstate\_getStorageEntries | available                                                            |
| childstate\_getStorageHash    | [documented](/broken/pages/9277f53e925829a372e10e6cfe7e93ecf61735c9) |
| childstate\_getStorageSize    | available                                                            |

## author

| Method                          | Availability                                                                        |
| ------------------------------- | ----------------------------------------------------------------------------------- |
| author\_hasKey                  | node-operator / local (unsafe)                                                      |
| author\_hasSessionKeys          | node-operator / local (unsafe)                                                      |
| author\_insertKey               | node-operator / local (unsafe)                                                      |
| author\_pendingExtrinsics       | [documented](/broken/pages/e3ab6b45a3015ce261c10f14d11a13395cc5a7e8)                |
| author\_removeExtrinsic         | node-operator / local (unsafe)                                                      |
| author\_rotateKeys              | node-operator / local (unsafe)                                                      |
| author\_rotateKeysWithOwner     | node-operator / local (unsafe)                                                      |
| author\_submitAndWatchExtrinsic | [documented](/broken/pages/48d092dd9df9be12b21f7779d8a811858c03b988) · subscription |
| author\_submitExtrinsic         | [documented](/broken/pages/fd74b41cf64051d2ae8021456665943ef033a0f0)                |
| author\_unwatchExtrinsic        | subscription teardown                                                               |

## payment

| Method                   | Availability                                                         |
| ------------------------ | -------------------------------------------------------------------- |
| payment\_queryFeeDetails | [documented](/broken/pages/556c583c976894b87b5381f9d29e5335f1e9b569) |
| payment\_queryInfo       | [documented](/broken/pages/11256e75ec547f6fd9e8a45a644cb7dcf7d4ac90) |

## transaction

| Method                     | Availability                                                         |
| -------------------------- | -------------------------------------------------------------------- |
| transaction\_v1\_broadcast | [documented](/broken/pages/e8cd85d5c794453a33fc929480941d78dcb64bbe) |
| transaction\_v1\_stop      | subscription teardown                                                |

## transactionWatch

| Method                               | Availability                                                                        |
| ------------------------------------ | ----------------------------------------------------------------------------------- |
| transactionWatch\_v1\_submitAndWatch | [documented](/broken/pages/5d734c745f48a5266b4ac1a07448e23b03ce3fa7) · subscription |
| transactionWatch\_v1\_unwatch        | subscription teardown                                                               |

## offchain

| Method                      | Availability                   |
| --------------------------- | ------------------------------ |
| offchain\_localStorageClear | node-operator / local (unsafe) |
| offchain\_localStorageGet   | node-operator / local (unsafe) |
| offchain\_localStorageSet   | node-operator / local (unsafe) |

## babe

| Method                | Availability                   |
| --------------------- | ------------------------------ |
| babe\_epochAuthorship | node-operator / local (unsafe) |

## bitswap

| Method           | Availability                                                         |
| ---------------- | -------------------------------------------------------------------- |
| bitswap\_v1\_get | [documented](/broken/pages/a367cd84efc3a5a728a673a1ed4c85ca329743f2) |

## aggregate

| Method                   | Availability                                                         |
| ------------------------ | -------------------------------------------------------------------- |
| aggregate\_statementPath | [documented](/broken/pages/96b0e3d4c61e71367f0eeab1297fbbd6c3912ef8) |

## hasStation

| Method                        | Availability                                                         |
| ----------------------------- | -------------------------------------------------------------------- |
| hasStation\_checkHTLCStatus   | [documented](/broken/pages/25abbd7abc93693fccd31a141c2c148e98488e5d) |
| hasStation\_getHtlcByHashLock | [documented](/broken/pages/5156acd1564814546dcc6a8dad52b4e298cbb7c4) |

## vk\_hash

| Method               | Availability                                                         |
| -------------------- | -------------------------------------------------------------------- |
| vk\_hash\_ezkl       | [documented](/broken/pages/3abdf5f97a6ff84fd74275b251d1d26f8a212478) |
| vk\_hash\_fflonk     | [documented](/broken/pages/2ee915f15d301ad7e0492fee3a743dd035128829) |
| vk\_hash\_groth16    | [documented](/broken/pages/5d5bcd5838ff6456354424d8e9081eca8a38348d) |
| vk\_hash\_plonky2    | [documented](/broken/pages/ffd9afef1a570cfccc4db8f01daaa16903b9f539) |
| vk\_hash\_risc0      | [documented](/broken/pages/276d94bc404384fc06d43a077d2f3ef3a1a038d0) |
| vk\_hash\_sp1        | [documented](/broken/pages/5b8eca4b790c2219f59349f94e7afb7d38482463) |
| vk\_hash\_ultrahonk  | [documented](/broken/pages/6ac73677b38f546b576227ff3b90380a2e4b4d22) |
| vk\_hash\_ultraplonk | [documented](/broken/pages/1156f51914908ec3b189a251c9a0cf98c0edfdc6) |

## account

| Method             | Availability |
| ------------------ | ------------ |
| account\_nextIndex | available    |

## subscribe

| Method             | Availability             |
| ------------------ | ------------------------ |
| subscribe\_newHead | subscription (WebSocket) |

## unsubscribe

| Method               | Availability          |
| -------------------- | --------------------- |
| unsubscribe\_newHead | subscription teardown |

## rpc

| Method       | Availability                                                         |
| ------------ | -------------------------------------------------------------------- |
| rpc\_methods | [documented](/broken/pages/cb9c43c303d00dd7a63389ec9b001d6693215838) |

## Notes

* FLOP finalizes with **AlephBFT**, not GRANDPA or BEEFY — the `grandpa_*`, `beefy_*`, and `mmr_*` method families are **not** served on this endpoint and do not appear above.
* The FLOP-specific namespaces are served and documented here: `hasStation_*` (HTLC atomic swaps), `aggregate_statementPath` (statement aggregation proofs), `bitswap_v1_get` (content-addressed block retrieval), and `vk_hash_*` (verifying-key hashes for the EZKL, fflonk, Groth16, Plonky2, RISC Zero, SP1, UltraHonk, and UltraPlonk proving systems used in Proof-of-Inference verification). Their parameter and response schemas are inferred from the method surface and standard conventions and are flagged for verification on each page.
* The modern JSON-RPC specification groups (`archive_v1_*`, `chainHead_v1_*`, `chainSpec_v1_*`, `transaction_v1_*`, `transactionWatch_v1_*`) are the stable, forward-looking API. A representative subset of `archive_v1_*` is documented; the `chainHead_v1_*` stateful follow/operation group is listed here and left as follow-on work.
* `Finalised`/`Finalized` and `NewHead`/`NewHeads` pairs are British/American spelling aliases of the same method.
* Node-operator / local (unsafe) methods appear because the endpoint lists them, but production applications should not rely on them.
