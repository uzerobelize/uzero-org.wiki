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

### Workflow 7: Managing the Account Lifecycle (Editing, Closing, and Re-opening)

*   **Goal:** To accurately reflect the real-world status of a financial account, including its closure, without losing historical data.
*   **Actor(s):** User.
*   **Triggering Event(s)::**
    *   `UserClickedEditAccount`: The user wants to change the name of an account.
    *   `UserClickedCloseAccount`: The user has closed a real-world bank account and wants it reflected in ZeroLedger.
*   **Main Steps:**
    1.  **Editing:** The user selects an `Account` and changes its `Name` (e.g., from "Chase Checking" to "Main Checking Account"). The system updates the `AccountDetails` value object within the `Account` aggregate.
    2.  **Closing:**
        a. The user selects an `Account` to close.
        b. The system first validates that the account's `CurrentBalance` is zero. If not, it prompts the user: "You must transfer the remaining balance to another account before closing."
        c. Once the balance is zero, the user confirms the action.
        d. The system calls a `close()` behavior on the `Account` aggregate, which changes its `Status` to `Closed`.
        e. The account is now hidden from standard selection menus (like for adding transactions) but remains fully visible in historical reports. The system will reject any new transactions being added to it.
    3.  **Re-opening:** A user might close an account by mistake.
        a. The user navigates to a "Closed Accounts" list.
        b. The user clicks "Re-open."
        c. The system calls a `reopen()` behavior, changing the `Account`'s `Status` back to `Active`.
*   **Emitted Domain Event(s):**
    *   **`AccountDetailsUpdated`**: Fired when an account's name or other non-critical details are changed.
    *   **`AccountClosed`**: A significant event signaling that an account is no longer active. Contains `AccountId`.
    *   **`AccountReopened`**: Signals that a previously closed account is now active again.

### Workflow 8: Managing Categorization Rules

*   **Goal:** To allow a user to create and manage a set of rules to automate the categorization of future transactions.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserNavigatedToRulesManagement`: The user decides to streamline their transaction review process.
*   **Main Steps:**
    1.  The user navigates to the "Rules" management screen.
    2.  The user clicks "Create New Rule."
    3.  The UI presents a form for building a `CategorizationRule`:
        *   **Conditions:** User adds one or more conditions (e.g., "Description contains 'Starbucks'", "Amount is less than $10").
        *   **Action:** User defines the outcome (e.g., "Set Category to 'Coffee Shops'").
        *   **Priority:** User can optionally set a priority to resolve conflicts if multiple rules match.
    4.  The user saves the rule, and a new `CategorizationRule` aggregate is persisted.
    5.  The user can later select an existing rule to edit its conditions/actions or to delete it.
*   **Emitted Domain Event(s):**
    *   **`CategorizationRuleCreated`**: Signals a new automation rule is available. The `RuleEngine` will now use this for future imports.
    *   **`CategorizationRuleUpdated`**: Fired when an existing rule is modified.
    *   **`CategorizationRuleDeleted`**: Fired when a rule is removed.

### Workflow 9: Exporting Transaction Data

*   **Goal:** To provide users with data portability and the ability to use their financial data in other applications (like spreadsheets for tax preparation).
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedExportData`: The user wants to get a copy of their ledger.
*   **Main Steps:**
    1.  The user navigates to a "Data Export" or "Settings" page.
    2.  The user selects the parameters for the export:
        *   **Accounts:** All accounts or a selection of specific accounts.
        *   **Date Range:** A predefined range (e.g., "Last Year," "Year to Date") or a custom start/end date.
        *   **Format:** The desired file format (e.g., CSV, OFX).
    3.  The user clicks "Generate Export."
    4.  A **"Transaction Export Service"** (a read-only service) queries the database for all `Transaction`s that match the user's criteria. This service should operate on a read-replica if possible to avoid impacting the performance of the main application.
    5.  The service formats the data into the chosen file type, ensuring all relevant fields (Date, Payee, Amount, Category, Memo, Splits) are included.
    6.  The system makes the generated file available for the user to download.
*   **Emitted Domain Event(s):**
    *   This is a **read-only workflow**. It is a crucial feature but does not change the state of the domain. Therefore, it consumes existing data but does not emit new domain events. It would, however, emit application-level events for auditing and monitoring purposes, such as:
    *   `UserDataExported`: An audit log event that contains `UserId`, `DateRange`, `Format`. This is important for security and compliance tracking.

### Workflow 10: Managing Scheduled and Recurring Transactions

*   **Goal:** To automate the entry of predictable, recurring transactions (like bills or paychecks) to enable cash flow forecasting and reduce manual data entry.
*   **Actor(s):** User, System.
*   **Triggering Event(s):**
    *   `UserClickedScheduleTransaction`: The user wants to set up a recurring bill or income.
*   **Main Steps:**
    1.  The user selects "Schedule a Transaction."
    2.  The UI presents a form to create a transaction *template*: the user enters the `Payee`, `Amount`, `Category`, and a `Memo`.
    3.  The user then defines the schedule: `StartDate`, `Frequency` (e.g., weekly, monthly, every 2nd Friday), and an optional `EndDate`.
    4.  The system creates a new **`ScheduledTransaction`** aggregate. This is a template, not a real transaction.
    5.  A daily system process (the "Scheduler") runs, querying for all `ScheduledTransaction`s that are due on that day.
    6.  For each due schedule, the Scheduler creates a new, real `Transaction` instance from the template's details.
    7.  **Crucial Design Decision:** The newly created `Transaction` can either be automatically posted to the ledger or, for bills, it can be created with a "Pending Approval" status, appearing in a "Upcoming Bills" list for the user to confirm payment.
*   **Emitted Domain Event(s):**
    *   **`ScheduledTransactionCreated`**: Signals that a new recurring template has been defined.
    *   **`ScheduledTransactionInstanceGenerated`**: Fired by the system's scheduler. This event is what leads to the creation of the actual transaction, which will then emit its own `TransactionAdded` event. This provides a clear audit trail from the schedule to the instance.

### Workflow 11: Tagging and Reporting for Business or Tax Purposes

*   **Goal:** To allow users (like freelancers or employees) to add flexible metadata (tags) to transactions for specialized reporting, such as expense reports or tax preparation.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedAddTag`: While reviewing a transaction, the user needs to mark it for a specific purpose beyond its category.
*   **Main Steps:**
    1.  While creating or editing a `Transaction`, the user sees a "Tags" field.
    2.  The user can either select an existing `Tag` (e.g., "#reimbursable", "#tax-deductible-2025") or create a new one on the fly. A single transaction can have multiple tags.
    3.  The system persists the list of associated `Tag`s with the `Transaction`.
    4.  This workflow directly enhances Workflow #9 (Exporting Transaction Data), as the export parameters can now include "Filter by Tag."
    5.  A user can generate a report of all transactions tagged "#reimbursable" for a specific date range to easily create an expense report.
*   **Emitted Domain Event(s):**
    *   **`TagCreated`**: Signals that a new tag is now available for use across the system.
    *   **`TransactionTagged`**: Fired when a tag is added to or removed from a transaction. Contains `TransactionId` and the list of `Tags`. This allows specialized reporting views to update.

### Workflow 12: Correcting a Past Reconciliation

*   **Goal:** To handle the difficult but necessary scenario where a previously reconciled period is discovered to be inaccurate (e.g., a bank error, a late-clearing check).
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedAdjustReconciliation`: The user discovers a discrepancy in a month that has already been reconciled and locked.
*   **Main Steps:**
    1.  The user navigates to the history for a specific `Account` and identifies a past `Reconciliation` that is now incorrect.
    2.  The user clicks "Make an adjustment."
    3.  The system creates a new **`ReconciliationAdjustment`** transaction. This is a special transaction type.
    4.  The user provides the `Date` (which must be within the reconciled period), the `Amount` of the adjustment (positive or negative), and a `Memo` explaining the reason for the correction (e.g., "Bank fee reversal from prior month").
    5.  This `ReconciliationAdjustment` is intrinsically linked to the original `Reconciliation` record it is correcting.
    6.  This action does *not* unlock the original reconciled transactions. Instead, this new transaction corrects the ending balance, ensuring that the *next* reconciliation will start from the correct, adjusted figure.
    7.  This preserves the integrity and audit trail of the original reconciliation while still allowing for the ledger to be made accurate.
*   **Emitted Domain Event(s):**
    *   **`ReconciliationAdjusted`**: A critical event for financial integrity. It signals that a historical, locked period has been programmatically corrected. Contains `ReconciliationId`, the new `ReconciliationAdjustmentTransactionId`, and the `Amount` of the adjustment. This allows reporting systems to accurately calculate historical account balances.