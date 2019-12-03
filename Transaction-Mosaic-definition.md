### Mosaic definition transaction

Before a mosaic can be created or transferred, a corresponding
definition of the mosaic has to be created and published to the network.
This is done via a **NewMosaicDefinitionTransaction()**.

- Following parameters are required:
  - **Nonce** - TODO
  - **Public Key** - public key of future mosaic owner
  - **Mosaic properties**:
      - supply mutable - The creator can choose between a definition
      that allows a mosaic supply change at a later point or a
      immutable supply. In the first case the creator is only allowed
      to decrease the supply within the limits of mosaics owned.
      - transferability - The creator can choose if the mosaic can be
      transferred to and from arbitrary accounts, or only allowing itself
      to be the recipient once transferred for the first time.
      - levymutable - TODO
      - divisibility - Determines up to what decimal place the mosaic can
      be divided. Divisibility of 3 means that a mosaic can be divided
      into smallest parts of 0.001 mosaics. The divisibility must be in
      the range of 0 and 6.
      - duration - The number of confirmed blocks we would like to rent
      our namespace for. Should be inferior or equal to namespace duration.

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bctestnet2.brimstone.xpxsirius.io:3000';

const networkType = publicTest;

/// Simple Account API AnnounceTransaction
void main() async {

  /// Creating a client instance
  /// xpx_chain_sdk uses the Dart's native HttpClient.
  /// Depending on the platform, you may want to use either
  /// the one which comes from dart:io or the BrowserClient
  /// example:
  /// 1- import 'package:http/browser_client.dart';
  /// 2- var client = newClient(config,  BrowserClient());
  final client = SiriusClient.fromUrl(baseUrl, null);

  final generationHash = await client.generationHash;

  /// Create an Account from a given Private key.
  final account = Account.fromPrivateKey(
      '5D39DFFB41BB92C5932C29BAB4E1E5AC2C1901784BF008DC937A8A460B925331',
      networkType);

  /// Create a Mosaic definition transaction.
  final mosaicDefinition = MosaicDefinitionTransaction(
    // The maximum amount of time to include the transaction in the blockchain.
      Deadline(hours: 1),
      mosaicNonce(),
      account.publicAccount.publicKey,
      MosaicProperties(true, true, 4, BigInt.from(10000)),
      // The network type
      networkType);

  print(mosaicDefinition.mosaicId.id);

  final stx = account.sign(mosaicDefinition, generationHash);

  try {
    final restTx = await client.transaction.announce(stx);
    print(restTx);
    print('Hash: ${stx.hash}');
    print('Signer: ${account.publicAccount.publicKey}');
  } on Exception catch (e) {
    print('Exception when calling Transaction->Announce: $e\n');
  }
}
```