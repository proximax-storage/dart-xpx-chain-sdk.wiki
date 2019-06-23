### Get AccountInfo for an account

Returns AccountInfo for an account.

- Following parameters required:
  - **Address** - address to get info from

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

  /// Create an Address from a given public key.
  final address = new Address.fromPublicKey('95DE2FFDCC397BB9688DA28A18A70FDD23F4CE2EF4240A4A7B6BAF5DFA07E5DC', networkType);

  try {
    final result = await client.account.getAccountInfo(address);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->GetAccountInfo: $e\n');
  }
}
```

### Get AccountInfo for multiple accounts

Returns AccountInfo for multiple accounts.

- Following parameters required:
  - **Addresses() Object** - addresses to get info from

``` dart
   final addressOne = new Address.fromPublicKey('95DE2FFDCC397BB9688DA28A18A70FDD23F4CE2EF4240A4A7B6BAF5DFA07E5DC', networkType);

  final addressTwo = new Address.fromPublicKey('C64FA80DB046F488CC1C480454834D4CAE8284DDC14D6E93332AD02E345FF2C5', networkType);

  final adds = <String>[];
  adds.add(addressOne.address);
  adds.add(addressTwo.address);

  try {
    final result = await client.account.getAccountsInfo(adds);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->GetAccountsInfo: $e\n');
  }
```

### Get confirmed transactions information

Gets an list of confirmed transaction for which an account is signer or recipient.
- Following parameters required:
  - **Public Account** - account to get transactions associated.

``` dart
/// Create an Address from a given public key.
  final addressOne = new PublicAccount.fromPublicKey('95DE2FFDCC397BB9688DA28A18A70FDD23F4CE2EF4240A4A7B6BAF5DFA07E5DC', networkType);

  try {
    final result = await client.account.transactions(addressOne);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->Transactions: $e\n');
  }
```

### Get incoming transactions information

- Gets an list of transactions for which an account is the recipient.
A transaction is said to be incoming regarding an account if the account is the recipient of a transaction.

- Following parameters required:
  - **Public Account** - account to get incoming transactions associated.

``` dart
  final addressOne = new PublicAccount.fromPublicKey('95DE2FFDCC397BB9688DA28A18A70FDD23F4CE2EF4240A4A7B6BAF5DFA07E5DC', networkType);

  try {
    final result = await client.account.incomingTransactions(addressOne);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->IncomingTransactions: $e\n');
  }
```

### Get outgoing transactions information

- Gets an list of transactions for which an account is the sender.
A transaction is said to be outgoing egarding an account if the account is the sender of a transaction.

- Following parameters required:
  - **Public Account** - account to get outgoing transactions associated.

``` dart
  final addressOne = new PublicAccount.fromPublicKey('95DE2FFDCC397BB9688DA28A18A70FDD23F4CE2EF4240A4A7B6BAF5DFA07E5DC', networkType);

  try {
    var result = await client.account.outgoingTransactions(addressOne);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->OutgoingTransactions: $e\n');
  }
```

### Get unconfirmed transactions information

- Gets the list of transactions for which an account is the sender or
receiver and which have not yet been included in a block.

- Following parameters required:
  - **Public Account** - account to get unconfirmed transactions associated.

``` dart
  final addressOne = new PublicAccount.fromPublicKey('95DE2FFDCC397BB9688DA28A18A70FDD23F4CE2EF4240A4A7B6BAF5DFA07E5DC', networkType);

  try {
    final result = await client.account.unconfirmedTransactions(addressOne);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->UnconfirmedTransactions: $e\n');
  }
```
