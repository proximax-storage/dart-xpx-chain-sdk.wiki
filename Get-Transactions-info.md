### Get transaction information by transaction id or hash

- Following parameters required:
  - **Transaction ID or hash** - identifier of transaction to get info about
    - Example transaction id: "5CF46C702596980001434443"
    - Example transaction hash: "D5671C2872419DCD7700DCC06E71273A3CBA61F08F9DCE86EBBFF8C2C7B8F45A"

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bctestnet1.xpxsirius.io:3000';

const networkType = publicTest;

void main() async {
  final config = new Config(baseUrl, networkType);

  /// Creating a client instance
  /// xpx_chain_sdk uses the Dart's native HttpClient.
  /// Depending on the platform, you may want to use either
  /// the one which comes from dart:io or the BrowserClient
  /// example:
  /// 1- import 'package:http/browser_client.dart';
  /// 2- var client = NewClient(config, new BrowserClient());
  final client = ApiClient.fromConf(config, null);

  const hash = 'D5671C2872419DCD7700DCC06E71273A3CBA61F08F9DCE86EBBFF8C2C7B8F45A';

  try {
    final result = await client.transaction.getTransaction(hash);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Transaction->GetTransaction: $e\n');
  }
}
```

### Get transaction informations for a given list of transaction ids or hashes

- Following parameters required:
  - **TransactionIds** - identifiers of transaction to get info about

```dart
  final txns = new TransactionIds();
  txns.transactionIds.add('C0B0C87B76C9C8333F734EA5EA758B4C2144DC47F1AA62981931BAF489726333');
  txns.transactionIds.add('BDD805FEAD00C53D114D670188046F3B0A12F9B1C2E6AF12FB8035FC9B0576EA');

  try {
    final result = await client.transaction.getTransactions(txns);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Transaction->GetTransactions: $e\n');
  }
```

