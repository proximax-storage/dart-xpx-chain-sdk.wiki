### Register root namespace transaction

* Following parameters are required:
  * **Namespace name** - name of namespace to create
  * **Duration** - duration of namespace life in blocks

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

  /// The namespace name.
  const parentNamespace = 'dartnamespace';

  /// Create a RootNamespace.
  final transaction = RegisterNamespaceTransaction.createRoot(
      // The maximum amount of time to include the transaction in the blockchain.
      Deadline(hours: 1),
      // The namespace name.
      parentNamespace,
      // The duration of the namespace.
      Uint64.fromInt(1000),
      // The network type
      networkType);

  final signedTransaction = await account.signTransaction(transaction, generationHash);

  try {
    final restTx1 = await client.transaction.announce(signedTransaction);
    print(restTx1);
    print('Signer: ${account.publicAccount.publicKey}');
    print('Hash: ${signedTransaction.hash}');
  } on Exception catch (e) {
    print('Exception when calling Transaction->Announce: $e\n');
  }

  /// Create a SubNamespace.
  final transaction2 = RegisterNamespaceTransaction.createSub(
      Deadline(hours: 1), 'vensubnamespace', parentNamespace, networkType);
      
  final signedTransaction2 = await account.signTransaction(transaction2, generationHash);

  try {
    final restTx2 = await client.transaction.announce(signedTransaction2);
    print(restTx2);
    print('Hash: ${signedTransaction2.hash}');
    print('Signer: ${account.publicAccount.publicKey}');
  } on Exception catch (e) {
    print('Exception when calling Transaction->Announce: $e\n');
  }
}
```