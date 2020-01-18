
`DYFStore` provides two optional reference implementations for storing transactions in the Keychain(`DYFStoreKeychainPersistence`) or in `NSUserDefaults`(`DYFStoreUserDefaultsPersistence`). 

For example:

### Store transaction

```
guard let url = DYFStore.receiptURL() else {
    self.refreshReceipt()
    return
}

do {
    let data = try Data(contentsOf: url)

    let info = self.purchaseInfo!
    let store = DYFStore.default
    let persister = store.keychainPersister!

    let transaction = DYFStoreTransaction()
    transaction.productIdentifier = info.productIdentifier
    if info.state! == .succeeded {
        transaction.state = DYFStoreTransactionState.purchased.rawValue
    } else if info.state! == .restored {
        transaction.state = DYFStoreTransactionState.restored.rawValue
        transaction.originalTransactionTimestamp = info.originalTransactionDate?.timestamp()
        transaction.originalTransactionIdentifier = info.originalTransactionIdentifier
    }

    transaction.transactionTimestamp = info.transactionDate?.timestamp()
    transaction.transactionIdentifier = info.transactionIdentifier
    transaction.transactionReceipt = data.base64EncodedString()
    persister.storeTransaction(transaction)

    // Makes the backup data.
    let uPersister = DYFStoreUserDefaultsPersistence()
    if !uPersister.containsTransaction(info.transactionIdentifier!) {
        uPersister.storeTransaction(transaction)
    }

    self.verifyReceipt(data)
} catch let error {

    DYFStoreLog("error: \(error.localizedDescription)")
    self.refreshReceipt()

    return
}
```

### Remove transaction

```
DispatchQueue.main.asyncAfter(delay: 1.5) {
    let info = self.purchaseInfo!
    let store = DYFStore.default
    let persister = store.keychainPersister!
    let identifier = info.transactionIdentifier!

    if info.state! == .restored {
        let transaction = store.extractRestoredTransaction(identifier)
        store.finishTransaction(transaction)

        persister.removeTransaction(info.originalTransactionIdentifier!)
    } else {

        let transaction = store.extractPurchasedTransaction(identifier)
        store.finishTransaction(transaction)
    }

    persister.removeTransaction(identifier)
}
```