### Mosaic supply change transaction

Mosaic supply change transaction is used to assign supply to a mosaic.
This is done via a **NewMosaicSupplyChangeTransaction()**.

- Following parameters are required:
  - **Mosaic Id** - Mosaic identifier.
  - **Direction**
    - `Increase`
    - `Decrease`
  - **Delta** - The amount of supply to increase or decrease.

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bctestnet1.xpxsirius.io:3000';

const networkType = publicTest;

/// Simple Account API AnnounceTransaction
void main() async {
  final config = Config(baseUrl, networkType);

  final client = ApiClient.fromConf(config, null);

  /// Create an Account from a given Private key.
  final account = Account.fromPrivateKey('68f50e10e5b8be2b7e9ddb687a667d6e94dd55fe02b4aed8195f51f9a242558b', networkType);

  /// Create a Mosaic Supply Change transaction.
  final mosaicSupplyChange = MosaicSupplyChangeTransaction(
    // The maximum amount of time to include the transaction in the blockchain.
      Deadline(hours: 1),
      increase,
      MosaicId.fromBigInt(BigInt.from(6392874329628787772)),
      BigInt.from(10000),
      // The network type
      networkType);

  final stx = account.sign(mosaicSupplyChange);

  final restTx = await client.transaction.announceTransaction(stx);
  print(restTx);
  print('Hash: ${stx.hash}');
  print('Signer: ${account.publicAccount.publicKey}');
}
```