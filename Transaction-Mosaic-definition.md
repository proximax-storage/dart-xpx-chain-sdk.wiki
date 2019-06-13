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

const baseUrl = "http://bctestnet1.xpxsirius.io:3000";

const networkType = PublicTest;

void main() async {
  var config = new NewConfig(baseUrl, networkType);

  var client = NewClient(config, null);

  /// Create an Account from a given Private key.
  var account = new Account.fromPrivateKey("C7724760A0C4E13723FF2EF491A51534D5EC45AE9A248E52DE52E91E2566ED16", networkType);

  /// Create a Mosaic definition transaction.
  var mosaicDefinition = new MosaicDefinitionTransaction(
      // The maximum amount of time to include the transaction in the blockchain.
      new Deadline(hours: 1),
      MosaicNonce(),
      account.publicAccount.publicKey,
      new MosaicProperties(true, true, true, 4, BigInt.from(1000)),
      new BigInt.from(1000),
      // The network type
      networkType);

  var stx = account.sign(mosaicDefinition);

  var restTx = await client.Transaction.AnnounceTransaction(stx);
  print(restTx);
  print("Hash: ${stx.hash}");
  print("Signer: ${account.publicAccount.publicKey}");
}
```