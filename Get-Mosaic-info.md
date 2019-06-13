### Get mosaic information

- Following parameters required:
  - **MosaicID** - mosaic identifier to get info about

```dart
import 'package:xpx_chain_sdk/xpx_sdk.dart';

const baseUrl = "http://bcstage1.xpxsirius.io:3000";

final networkType = PublicTest;

/// Simple Mosaic API request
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

  try {
    var result = await client.Mosaic.GetMosaic(XpxMosaicId);
    print(result);
  } catch (e) {
    print("Exception when calling Mosaic->GetMosaic: $e\n");
  }
}
```

### Get information for list of mosaics

- Following parameters required:
  - **MosaicIds** - mosaics identifiers to get info about

```dart
  MosaicIds Ids = new MosaicIds();
  Ids.add(XpxMosaicId);

  try {
    var result = await client.Mosaic.GetMosaics(Ids);
    print(result);
  } catch (e) {
    print("Exception when calling Mosaic->GetMosaics: $e\n");
  }
```

### Get readable names for a set of mosaics

- Following parameters required:
  - **MosaicIds** - mosaics identifiers to get info about

```dart
  MosaicIds Ids = new MosaicIds();
  Ids.add(XpxMosaicId);
  
  try {
    var result = await client.Mosaic.GetMosaicsName(Ids);
    print(result);
  } catch (e) {
    print("Exception when calling Mosaic->GetMosaicsName: $e\n");
  }
```