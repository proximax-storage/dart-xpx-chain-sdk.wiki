### Aggregate complete transaction

Aggregate Complete transaction is a method to execute multiple
transactions at once. To be valid, all transactions included in
aggregate complete should be signed by aggregate complete transaction
owner. If valid, it will be included in a block.

- Following parameters required:
  - **Inner transactions** - List of transactions signed by aggregate complete owner.
  Other aggregate transactions are not allowed as inner transactions.

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bctestnet1.xpxsirius.io:3000';

const networkType = publicTest;

/// Simple Account API AnnounceTransaction
void main() async {
  final config = Config(baseUrl, networkType);

  final client = ApiClient.fromConf(config, null);

  /// Create an Account from a given Private key.
  final account = Account.fromPrivateKey('52BFDA0BDC6456ECAF78B8D2046A8ECB1D951B5BB95EE37165627959DD7C029E', networkType);

  /// Create an Address from a given Public key.
  final recipient = Address.fromPublicKey('A19FCEBC0EDC3A862E81640B410EFAF2F67D8F22E43350EC9F03BFA35544ABB3', networkType);

  final deadline = Deadline(hours: 1);

  /// Create a new transaction type transfer
  final ttxOne = TransferTransaction(
    // The maximum amount of time to include the transaction in the blockchain.
      deadline,
      // The Address of the recipient account.
      recipient,
      // The List of mosaic to be sent.
      [xpx(52)],
      // The transaction message of 1024 characters.
      new Message.plainMessage('From ProximaX Dart SDK UNO'),
      networkType);

  /// Create a new transaction type transfer
  final ttxTwo = TransferTransaction(
    // The maximum amount of time to include the transaction in the blockchain.
      deadline,
      // The Address of the recipient account.
      recipient,
      // The List of mosaic to be sent.
      [xpx(28)],
      // The transaction message of 1024 characters.
      Message.plainMessage('From ProximaX Dart SDK DOS'),
      networkType);

  ttxOne.toAggregate = account.publicAccount;
  ttxTwo.toAggregate = account.publicAccount;

  // Create Aggregate complete transaction.
  final aggregateTransaction = AggregateTransaction(deadline, [ttxOne, ttxTwo], networkType);

  final stx = account.sign(aggregateTransaction);

  final restTx = await client.transaction.announceTransaction(stx);
  print(restTx);
  print('Hash: ${stx.hash}');
  print('Signer: ${account.publicAccount.publicKey}');
}
```