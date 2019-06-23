### Get mosaic information

- Following parameters required:
  - **MosaicID** - mosaic identifier to get info about

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = 'http://bcstage1.xpxsirius.io:3000';

const networkType = publicTest;

/// Simple Mosaic API request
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
    final result = await client.mosaic.getMosaic(xpxMosaicId);
    print(result);
  } on Exception catch (e){
    print('Exception when calling Mosaic->GetMosaic: $e\n');
  }
}
```

### Get information for list of mosaics

- Following parameters required:
  - **MosaicIds** - mosaics identifiers to get info about

```dart
  MosaicIds Ids = new MosaicIds();
  Ids.add(xpxMosaicId);

  try {
    final result = await client.mosaic.getMosaics(Ids);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Mosaic->GetMosaics: $e\n');
  }```

### Get readable names for a set of mosaics

- Following parameters required:
  - **MosaicIds** - mosaics identifiers to get info about

```dart
  MosaicIds Ids = new MosaicIds();
  Ids.add(xpxMosaicId);

  try {
    final result = await client.mosaic.getMosaicsName(Ids);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Mosaic->getMosaicsName: $e\n');
  }
```