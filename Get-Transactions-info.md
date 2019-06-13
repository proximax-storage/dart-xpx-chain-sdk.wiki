### Get transaction information by transaction id or hash

- Following parameters required:
  - **Transaction ID or hash** - identifier of transaction to get info about
    - Example transaction id: "5CF46C702596980001434443"
    - Example transaction hash: "D5671C2872419DCD7700DCC06E71273A3CBA61F08F9DCE86EBBFF8C2C7B8F45A"

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = "http://bctestnet1.xpxsirius.io:3000";

final networkType = PublicTest;

void main() async {
  var config = new NewConfig(baseUrl, networkType);

  /// Creating a client instance
  /// xpx_chain_sdk uses the Dart's native HttpClient.
  /// Depending on the platform, you may want to use either
  /// the one which comes from dart:io or the BrowserClient
  /// example:
  /// 1- import 'package:http/browser_client.dart';
  /// 2- var client = NewClient(config, new BrowserClient());
  var client = NewClient(config, null);

  var hash = "D5671C2872419DCD7700DCC06E71273A3CBA61F08F9DCE86EBBFF8C2C7B8F45A";

  try {
    var result = await client.Transaction.GetTransaction(hash);
    print(result);
  } catch (e) {
    print("Exception when calling Transaction->GetTransaction: $e\n");
  }
}
```

### Get transaction informations for a given array of transaction ids or hashes

- Following parameters required:
  - **TransactionIds ID or hash** - identifiers of transaction to get info about
    - Example transaction id: "5BB4D6E2415CD84B7971BBAA"
    - Example transaction hash: "C95B61BF128BF8D7ED12B997197F2CC220BF33A19BBCF10C67B22086BED85ED6"

```dart
  var txns = new TransactionIds();
  txns.transactionIds.add("C0B0C87B76C9C8333F734EA5EA758B4C2144DC47F1AA62981931BAF489726333");
  txns.transactionIds.add("BDD805FEAD00C53D114D670188046F3B0A12F9B1C2E6AF12FB8035FC9B0576EA");

  try {
    var result = await client.Transaction.GetTransactions(txns);
    print(result);
  } catch (e) {
    print("Exception when calling Transaction->GetTransactions: $e\n");
  }
```
