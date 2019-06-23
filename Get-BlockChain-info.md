### Get the current height of the chain

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://54.255.178.204:3000';

const networkType = publicTest;

/// Simple BlockChain API request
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

  try {
    final result = await client.blockChain.getBlockchainHeight();
    print(result);
  } on Exception catch (e) {
    print('Exception when calling BlockChain->GetBlockchainHeight: $e\n');
  }
}
```

### Get BlockInfo for a given block height

- Following parameters required:
  - **Height** - height of block to get info from

```dart
  try {
    final height = BigInt.from(1);
    final result = await client.blockChain.getBlockByHeight(height);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling BlockChain->GetBlockByHeight: $e\n');
  }
```

### Get an list of BlockInfo for a given block height and limit

- Following parameters required:
  - **Height** - height of block to get info from
  - **Limit** - how many block infos to return

```dart
  final height = BigInt.from(1);
  const limit = 50;
  try {
    final result =
    await client.blockChain.getBlocksByHeightWithLimit(height, limit);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling BlockChain->GetBlocksByHeightWithLimit: $e\n');
  }
```

### Get transactions from a block

- Following parameters required:
  - **Height** - height of block to get transactions from

```dart
  final height = BigInt.from(1);
  try {
    final result =
    await client.blockChain.getBlockTransactions(height);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling BlockChain->GetBlockTransactions: $e\n');
  }
```

### Get the storage information

```dart
  try {
    final result = await client.blockChain.getDiagnosticStorage();
    print(result);
  } on Exception catch (e) {
    print('Exception when calling BlockChain->GetDiagnosticStorage: $e\n');
  }
```

### Get the current score of the chain

```dart
  try {
    final result = await client.blockChain.getBlockchainScore();
    print(result);
  } on Exception catch (e) {
    print('Exception when calling BlockChain->GetBlockchainScore: $e\n');
  }
```
