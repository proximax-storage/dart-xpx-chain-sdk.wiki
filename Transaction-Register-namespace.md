### Register root namespace transaction

* Following parameters are required:
  * **Namespace name** - name of namespace to create
  * **Duration** - duration of namespace life in blocks

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bctestnet1.xpxsirius.io:3000';

const networkType = publicTest;

/// Simple Account API AnnounceTransaction
void main() async {
  final config = Config(baseUrl, networkType);

  final client = ApiClient.fromConf(config, null);

  /// Create an Account from a given Private key.
  final account = Account.fromPrivateKey('07CC9EAB83D182AE036B1FADD5EE4A343E2CBFD965784D4CB28B6A9B6C582508', networkType);

  /// The namespace name.
  const parentNamespace = 'dartnamespace';

  /// Create a new transaction type RegisterNamespaceTransaction.
  /// type RootNamespace.
  final tx = RegisterNamespaceTransaction.createRoot(
    // The maximum amount of time to include the transaction in the blockchain.
      Deadline(hours: 1),
      // The namespace name.
      parentNamespace,
      // The duration of the namespace.
      BigInt.from(1000),
      // The network type
      networkType);
  final stx = account.sign(tx);

  final restTx = await client.transaction.announceTransaction(stx);
  print(restTx);
  print('Hash: ${stx.hash}');
  print('Signer: ${account.publicAccount.publicKey}');
}
```

### Register sub namespace transaction

* Following parameters are required:
  * **Namespace name** - name of namespace to create
  * **Parent namespace name** - parent namespace name

```dart
  final tx2 = new RegisterNamespaceTransaction.createSub(
      new Deadline(hours: 1),
      'vensubnamespace',
      parentNamespace,
      networkType);
  final stx2 = account.sign(tx2);

  final restTx2 = await client.transaction.announceTransaction(stx2);
  print(restTx2);
  print('Hash: ${stx2.hash}');
  print('Signer: ${account.publicAccount.publicKey}');
```