### Mosaic definition transaction

Before a mosaic can be created or transferred, a corresponding
definition of the mosaic has to be created and published to the network.
This is done via a **NewMosaicDefinitionTransaction()**.

- Following parameters are required:
  - **Nonce** - Number used only once. Randomly generated using **MosaicNonce.random()**.
  - **Public Key** - public key of future mosaic owner
  - **Mosaic properties**:
      - **supply mutable** - If set to true, the mosaic supply can change at a later point. Otherwise, the mosaic supply remains immutable.
      - **transferability** - If set to true, the mosaic can be transferred between arbitrary accounts. Otherwise, the mosaic can be only transferred back to the mosaic creator.
      - **divisibility** - Determines up to what decimal place the mosaic can
      be divided. Divisibility of 3 means that a mosaic can be divided
      into smallest parts of 0.001 mosaics. The divisibility must be in
      the range of 0 and 6.
      - **duration** - Specifies the number of confirmed blocks the mosaic is rented for. Duration is allowed to lie up to 3650 days (10 years). To create non-expiring mosaics, leave this property undefined.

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

  /// Create a Mosaic definition transaction.
  final mosaicDefinition = MosaicDefinitionTransaction.create(
      // The maximum amount of time to include the transaction in the blockchain.
      Deadline(hours: 1),
      MosaicNonce.random(),
      account.publicAccount,
      MosaicProperties.create(
          supplyMutable: true,
          transferable: true,
          divisibility: 4,
          duration: Uint64.fromInt(10000)),
      // The network type
      networkType);

  final signedTransaction =
      await account.signTransaction(mosaicDefinition, generationHash);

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