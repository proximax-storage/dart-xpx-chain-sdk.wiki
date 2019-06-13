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