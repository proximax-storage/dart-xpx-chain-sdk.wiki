### Transfer Transaction

Transfer transaction is used to send assets between two accounts. It can hold a message of length 1024.
To create Transfer Transaction use **NewTransferTransaction()**.

- Following parameters required:
  - **Recipient** - The address of the recipient account.
  - **Mosaics** - The List of mosaics to be sent.
  - **Message** - The transaction message of 1024 characters.

```dart
const networkType = publicTest;

/// Simple Account API AnnounceTransaction
void main() async {
  final config = Config(baseUrl, networkType);

  final client = ApiClient.fromConf(config, null);

  /// Create an Account from a given Private key.
  final account = Account.fromPrivateKey('52BFDA0BDC6456ECAF78B8D2046A8ECB1D951B5BB95EE37165627959DD7C029E', networkType);

  /// Create an Address from a given Public key.
  final recipient = Address.fromPublicKey('68f50e10e5b8be2b7e9ddb687a667d6e94dd55fe02b4aed8195f51f9a242558b', networkType);

  /// Create a new transaction type transfer
  final txn = TransferTransaction(
    // The maximum amount of time to include the transaction in the blockchain.
      Deadline(hours: 1),
      // The Address of the recipient account.
      recipient,
      // The List of mosaic to be sent.
      [xpx(15)],
      // The transaction message of 1024 characters.
      Message.plainMessage('From ProximaX Dart SDK'),
      networkType);

  final stx = account.sign(txn);

  final restTx = await client.transaction.announceTransaction(stx);
  print(restTx);
  print('Hash: ${stx.hash}');
  print('Signer: ${account.publicAccount.publicKey}');
}
```