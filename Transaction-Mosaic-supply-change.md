### Mosaic supply change transaction

Mosaic supply change transaction is used to assign supply to a mosaic.
This is done via **MosaicSupplyChangeTransaction.create()**.

- Following parameters are required:
  - **Direction**
    - `increase`
    - `decrease`
  - **Mosaic Id** - Mosaic identifier.
  - **Delta** - The amount of supply to increase or decrease.

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bctestnet3.brimstone.xpxsirius.io:3000';

/// Creating a client instance
/// xpx_chain_sdk uses the Dart's native HttpClient.
/// Depending on the platform, you may want to use either
/// the one which comes from dart:io or the BrowserClient
/// example:
/// 1- import 'package:http/browser_client.dart';
/// 2- var client = newClient(config,  BrowserClient());
final client = SiriusClient.fromUrl(baseUrl, null);

/// Simple Account API AnnounceTransaction
void main() async {

  final networkType = await client.networkType;
  final generationHash = await client.generationHash;

  /// Create an Account from a given Private key.
  final account = await Account.fromPrivateKey(
      '5D39DFFB41BB92C5932C29BAB4E1E5AC2C1901784BF008DC937A8A460B925331',
      networkType);

  /// Create a Mosaic Supply Change transaction.
  final mosaicSupplyChange = MosaicSupplyChangeTransaction.create(
      // The maximum amount of time to include the transaction in the blockchain.
      Deadline(hours: 1),
      increase,
      MosaicId.fromId(Uint64.fromHex("09A28D7BDFFE50E4")),
      Uint64.fromInt(10000),
      // The network type
      networkType);

  final signedTransaction = await account.signTransaction(mosaicSupplyChange, generationHash);

  try {
    final restTx = await client.transaction.announce(signedTransaction);
    print(restTx);
    print('Hash: ${signedTransaction.hash}');
    print('Signer: ${account.publicAccount.publicKey}');
  } on Exception catch (e) {
    print('Exception when calling Transaction->Announce: $e\n');
  }
}
```