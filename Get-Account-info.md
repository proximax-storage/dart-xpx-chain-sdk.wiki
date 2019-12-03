### Get AccountInfo for an account

Returns AccountInfo for an account.

- Following parameters required:
  - **Address** - address to get info from

```dart
 /// Simple Account API request
import 'package:xpx_chain_sdk/xpx_sdk.dart';

void main() async {
  const baseUrl = 'http://bctestnet2.brimstone.xpxsirius.io:3000';

  const networkType = publicTest;

  /// Creating a client instance
  /// xpx_chain_sdk uses the Dart's native HttpClient.
  /// Depending on the platform, you may want to use either
  /// the one which comes from dart:io or the BrowserClient
  /// example:
  /// 1- import 'package:http/browser_client.dart';
  /// 2- var client = newClient(config,  BrowserClient());
  final client = SiriusClient.fromUrl(baseUrl, null);

  /// Create an Address from a given public key.
  final accountOne = Address.fromPublicKey('3B49BF0A08BB7528E54BB803BEEE0D935B2C800364917B6EFF331368A4232FD5',
      networkType);

  try {
    final result = await client.account.getAccountInfo(accountOne);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->GetAccountInfo: $e\n');
  }
}
```

### Get AccountInfo for multiple accounts

Returns AccountInfo for multiple accounts.

- Following parameters required:
  - **List Addresses** - addresses to get info from

``` dart
  /// Create an Address from a given public key.
  final accountOne = Address.fromPublicKey('0D5248B9F8A9F8182DD2379F90F53906F054CC3A6C9FE621B291FD1212A7596A',
      networkType);

  /// Create an Address from a given public key.
  final addressTwo = Address.fromPublicKey('3B49BF0A08BB7528E54BB803BEEE0D935B2C800364917B6EFF331368A4232FD5',
      networkType);

  try {
    final result = await client.account.getAccountsInfo([accountOne, addressTwo]);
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
  /// Create an PublicAccount from a given public key.
  final accountOne = PublicAccount.fromPublicKey('0D5248B9F8A9F8182DD2379F90F53906F054CC3A6C9FE621B291FD1212A7596A',
      networkType);

  try {
    final result = await client.account.transactions(accountOne);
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
  /// Create an PublicAccount from a given public key.
  final accountOne = PublicAccount.fromPublicKey('0D5248B9F8A9F8182DD2379F90F53906F054CC3A6C9FE621B291FD1212A7596A',
      networkType);

  try {
    final result = await client.account.incomingTransactions(accountOne);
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
  /// Create an PublicAccount from a given public key.
  final accountOne = PublicAccount.fromPublicKey('0D5248B9F8A9F8182DD2379F90F53906F054CC3A6C9FE621B291FD1212A7596A',
      networkType);

  try {
    final result = await client.account.outgoingTransactions(accountOne);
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
  /// Create an PublicAccount from a given public key.
  final accountOne = PublicAccount.fromPublicKey('0D5248B9F8A9F8182DD2379F90F53906F054CC3A6C9FE621B291FD1212A7596A',
      networkType);

  try {
    final result = await client.account.unconfirmedTransactions(accountOne);
    print(result);
  } on Exception catch (e) {
    print('Exception when calling Account->UnconfirmedTransactions: $e\n');
  }
```
