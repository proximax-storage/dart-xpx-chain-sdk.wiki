### Get the current network type of the chain

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bctestnet1.xpxsirius.io:3000';

const networkType = publicTest;

void main() async {
  final config = Config(baseUrl, networkType);

  /// Creating a client instance
  /// xpx_chain_sdk uses the Dart's native HttpClient.
  /// Depending on the platform, you may want to use either
  /// the one which comes from dart:io or the BrowserClient
  /// example:
  /// 1- import 'package:http/browser_client.dart';
  /// 2- var client = NewClient(config, new BrowserClient());
  final client = ApiClient.fromConf(config, null);

  try {
    final result = await client.node.getNodeInfo();
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Transaction->GetNodeInfo: $e\n');
  }
}
```

### Get additional information about the application running on a node.

```dart
 try {
    final result = await client.node.getNodeTime();
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Transaction->GetNodeTime: $e\n');
  }
```