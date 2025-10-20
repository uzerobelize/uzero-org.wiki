### Workflow 1: Ingesting and Reviewing Bank Transactions

*   **Goal:** To securely import raw transaction data from a bank, identify potential duplicates, and prepare it for user approval.
*   **Actor(s):** System, User.
*   **Triggering Event(s):**
    *   `ScheduledFetchTriggered`: A time-based system event (e.g., daily cron job) that initiates a data fetch from a connected bank.
    *   `UserClickedRefreshConnection`: The user manually requests a sync with their bank.
*   **Main Steps:**
    1.  The system establishes a connection to the bank via the `BankConnection` details.
    2.  It fetches raw transaction data that has appeared since the last successful sync.
    3.  A new `ImportSession` aggregate is created with a "Pending Review" status, containing all the new raw data as `StagedTransaction`s.
    4.  The `ImportSession`'s `identifyMatches` behavior is executed. It compares each `StagedTransaction` against all existing `Transaction`s in the user's accounts, flagging potential duplicates based on amount, date, and description.
    5.  The system's `RuleEngine` is invoked to pre-categorize any `StagedTransaction`s that match a user's `CategorizationRule`.
*   **Emitted Domain Event(s):**
    *   **`BankDataImported`**: Signals that new, raw data has been fetched and is ready for user review. Contains `ImportSessionId`, `NumberOfStagedTransactions`. This is the primary trigger for the UI to show a notification badge on the "Imports" screen.

### Workflow 2: Approving and Merging Staged Transactions

*   **Goal:** For the user to confirm the accuracy of imported data and commit it to the official account ledger.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserNavigatedToImportReview`: The user sees the notification from the `BankDataImported` event and clicks to review the transactions.
*   **Main Steps:**
    1.  The user views the list of `StagedTransaction`s in the `ImportSession`.
    2.  The user selects a `StagedTransaction` and chooses an action:
        *   **Approve:** The user confirms the category, adds a memo, and approves. The system creates a new `Transaction` aggregate, persists it, and updates the `Account`'s balances.
        *   **Merge:** The transaction was flagged as a duplicate of an existing manual entry. The user confirms the match. The system updates the existing `Transaction` with the bank's metadata and discards the staged one.
        *   **Split:** The user initiates the "Split Transaction" workflow before approving.
        *   **Delete/Ignore:** The user decides this transaction is not relevant (e.g., a credit card pre-authorization that was reversed). The `StagedTransaction` is marked as ignored.
    3.  This process is repeated until the `ImportSession` is empty.
*   **Emitted Domain Event(s):**
    *   **`TransactionAdded`**: Emitted for each newly approved transaction. This is the **most important event in the entire system**. It contains `TransactionId`, `AccountId`, `Amount`, `Category`, `Date`, etc. It is the primary trigger for the "Budgeting & Planning" context to update spending.
    *   **`TransactionMatched`**: Emitted when a user merges a staged transaction with a manual one. Provides an audit trail.

### Workflow 3: Manually Creating a Transaction

*   **Goal:** To allow a user to record a transaction that hasn't (or won't) come through a bank feed, such as a cash purchase.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedAddTransaction`: The user clicks the "+" button to manually add an entry.
*   **Main Steps:**
    1.  The user selects the `Account` for the transaction (e.g., "Cash Wallet").
    2.  The user enters the `Amount`, `Date`, `Description`, and selects a `Category`.
    3.  The user clicks "Save."
    4.  The system retrieves the chosen `Account` aggregate.
    5.  It calls the `addTransaction` behavior on the `Account` aggregate, which creates the new `Transaction` and updates the `Account`'s balances in a single atomic operation.
*   **Emitted Domain Event(s):**
    *   **`TransactionAdded`**: Same as in Workflow 2. This event is agnostic to the source of the transaction (manual vs. imported), allowing all downstream consumers to react identically.

### Workflow 4: Creating an Inter-Account Transfer

*   **Goal:** To accurately model the movement of funds from one user account to another, ensuring no money is created or destroyed.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedCreateTransfer`: The user initiates the transfer workflow.
*   **Main Steps:**
    1.  The user selects the `SourceAccount` (e.g., "Savings") and the `DestinationAccount` (e.g., "Checking").
    2.  The user enters the `Amount` and `Date`.
    3.  The system creates a `Transfer` aggregate.
    4.  The user clicks "Confirm."
    5.  The system calls the `execute` behavior on the `Transfer` aggregate.
    6.  This behavior creates *two* linked `Transaction` entities in a single atomic database transaction:
        *   One `Transaction` in the `SourceAccount` with a negative amount.
        *   One `Transaction` in the `DestinationAccount` with a positive amount.
    7.  Both transactions share the same `LinkedTransferId`.
*   **Emitted Domain Event(s):**
    *   **`TransferExecuted`**: A high-level event signaling the entire transfer operation was successful. Contains `TransferId`, `SourceAccountId`, `DestinationAccountId`, `Amount`.
    *   **`TransactionAdded`** (emitted twice): The system emits this event for *each side* of the transfer. This allows other contexts to react to the individual account movements while the `TransferExecuted` event can be used for more specific reporting.

### Workflow 5: Reconciling an Account

*   **Goal:** To verify and lock the transaction history for an account against an official statement, ensuring 100% accuracy.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedReconcileAccount`: The user decides to reconcile their monthly statement.
*   **Main Steps:**
    1.  The user selects an `Account` to reconcile.
    2.  The user enters the `StatementDate` and `EndingBalance` from their official bank statement.
    3.  The system creates a `Reconciliation` aggregate with a "Started" status.
    4.  The UI displays all `Uncleared` transactions for that account.
    5.  The user checks off transactions that appear on their statement. For each check, the transaction's `ReconciliationStatus` is updated to `Cleared`.
    6.  When the sum of `Cleared` transactions results in a calculated balance that matches the user-provided `EndingBalance`, the system enables the "Finish" button.
    7.  The user clicks "Finish."
    8.  The `Reconciliation` aggregate's `complete` behavior is called. It changes its status to "Completed" and locks all associated `Transaction`s from being edited.
*   **Emitted Domain Event(s):**
    *   **`AccountReconciliationStarted`**: Signals the beginning of the reconciliation process.
    *   **`TransactionCleared`**: Fired for each transaction the user checks off. Useful for real-time UI updates.
    *   **`AccountReconciled`**: A crucial event signaling that a portion of the account's history is now verified and locked. Contains `ReconciliationId`, `AccountId`, `StatementDate`, `EndingBalance`. This is the primary trigger for the "Budgeting & Planning" context to allow a `BudgetPeriod` to be finalized.

### Workflow 6: Voiding a Transaction

*   **Goal:** To correctly reverse a mistaken transaction without deleting it, maintaining a complete audit trail.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedVoidTransaction`: The user identifies an error and chooses to void it.
*   **Main Steps:**
    1.  The user selects a `Transaction`.
    2.  The system checks the transaction's status. If it has been `Cleared` in a reconciliation, the user is warned that voiding it will "un-reconcile" the account and is encouraged to create a reversing entry instead.
    3.  If the user proceeds, the `void` behavior is called on the `Transaction`.
    4.  The `Transaction`'s `Status` is changed to `Void`.
    5.  The parent `Account` aggregate recalculates its balances, ignoring any transaction marked as `Void`.
*   **Emitted Domain Event(s):**
    *   **`TransactionVoided`**: Signals that a transaction has been reversed. Contains `TransactionId`, `AccountId`. This tells downstream consumers (like the Budgeting context) to also reverse the impact of this transaction.