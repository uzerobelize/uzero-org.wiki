Domain Model for "Transaction & Accounting"

#### The `Account` Aggregate (Refined)

The `Account` remains the central aggregate, but its role as a guardian of consistency is even more critical.

*   **Aggregate Root:** `Account`
*   **Properties:**
    *   `AccountId` (Identifier)
    *   `UserId`
    *   `AccountDetails` (Value Object)
    *   `Status` (Value Object: `AccountStatus` with values `Active`, `Closed`, `Frozen`)
    *   `ClearedBalance` (Value Object: `Money`)
    *   `CurrentBalance` (Value Object: `Money` - includes pending transactions)
    *   A collection of `Transaction` root entities.
*   **Behaviors (Key Methods):**
    *   `addTransaction(...)`: Creates and adds a new transaction. Enforces rules like "no transactions on a `Closed` account."
    *   `postTransaction(transactionId)`: Changes a transaction's status from `Pending` to `Posted`, updating both `ClearedBalance` and `CurrentBalance`.
    *   `startReconciliation()`: Initiates the reconciliation process for this account.
*   **Invariants (Business Rules):**
    *   The `ClearedBalance` must equal the sum of all `Posted` transactions.
    *   The `CurrentBalance` must equal the sum of all `Posted` and `Pending` transactions.
    *   New transactions cannot be added to an account with a `Closed` status.

#### The `Transaction` Entity (Detailed Model)

This is no longer a simple entity but a complex object with its own internal structure and lifecycle. It is the root of its own small "Transaction" aggregate within the Account.

*   **Entity Root:** `Transaction`
*   **Core Properties:**
    *   `ImportSessionId` (Optional, links back to its import batch for traceability).
    *   `CurrencyGainLoss` (Value Object: `Money`, optional). This field is populated automatically by the system when FX adjustments are needed.
    *   `TransactionId` (Identifier)
    *   `BankTransactionId` (Optional, from bank import)
    *   `ParentAmount` (Value Object: `Money` - The total amount from the bank statement)
    *   `Date` (The date the transaction occurred)
    *   `Status` (Value Object: `TransactionStatus` with values `Pending`, `Posted`, `Void`)
    *   `ReconciliationStatus` (Value Object: `ReconciliationStatus` with values `Uncleared`, `Cleared`)
    *   `LinkedTransferId` (Optional, links to the other half of a transfer)
    *   A collection of `TransactionSplit` entities.
*   **Entities (within the Transaction):**
    *   `TransactionSplit`
        *   **Properties:** `CategoryId`, `Amount` (Value Object: `Money`), `Memo`.
*   **Behaviors:**
    *   `split(...)`: Replaces the default single split with multiple splits. It must validate that the sum of split amounts equals the `ParentAmount`.
    *   `editDetails(...)`: Allows changing memo, payee, etc. Throws an error if the transaction is in a state that forbids edits (e.g., `Cleared`).
    *   `void()`: Marks the transaction status as `Void` and triggers balance recalculation.
    *   `linkToOriginal(originalTransactionId)`: Used for refunds to create a clear audit trail.
*   **Invariants:**
    *   The sum of all `TransactionSplit` amounts must always equal the `ParentAmount` of the `Transaction`.
    *   A `Cleared` transaction cannot have its amount, date, or splits edited.
    *   A `Void` transaction has no impact on any account balance.

#### New Aggregate: `Transfer`

Because a transfer must enforce consistency *across two `Account` aggregates*, it must be modeled as its own aggregate.

*   **Aggregate Root:** `Transfer`
*   **Properties:**
    *   `TransferId` (Identifier)
    *   `SourceAccountId`
    *   `DestinationAccountId`
    *   `Amount` (Value Object: `Money`)
    *   `Date`
    *   `Memo`
    *   `Type` (Value Object: `TransferType` with values `Standard`, `CreditCardPayment`)
    *   `SourceAmount` (Value Object: `Money` - e.g., 100.00 USD)
    *   `DestinationAmount` (Value Object: `Money` - e.g., 92.00 EUR)
    *   `ExchangeRate` (Decimal - The rate used for the conversion)
*   **Behaviors:**
    *   `execute()`: This is the primary command. When executed, this aggregate creates the two linked `Transaction` entities and adds them to their respective `Account` repositories. This happens in a single, atomic operation.
    *   `edit(...)`: When a transfer is edited, this aggregate is responsible for finding and updating *both* linked `Transaction` entities simultaneously.
    *   `delete()`: Voids or deletes *both* linked `Transaction` entities together.

#### New Aggregate: `Reconciliation`

This formalizes the reconciliation process into a first-class domain concept, creating a historical record and enforcing rules.

*   **Aggregate Root:** `Reconciliation`
*   **Properties:**
    *   `ReconciliationId` (Identifier)
    *   `AccountId`
    *   `StatementDate`
    *   `EndingBalance` (Value Object: `Money` - The balance from the bank statement)
    *   A list of `TransactionId`s that were cleared in this reconciliation.
*   **Behaviors:**
    *   `complete()`: The final step. The system validates that the sum of all transactions marked as `Cleared` plus the previous reconciliation's `EndingBalance` equals the current `EndingBalance`. Upon success, it locks all associated transactions from being edited.

#### New Aggregate: `ImportSession`

This aggregate is the gateway for all external data. It encapsulates the "staging area" workflow you described, ensuring no raw data pollutes the main ledger until it's been reviewed and approved by the user.

*   **Aggregate Root:** `ImportSession`
*   **Properties:**
    *   `ImportSessionId` (Identifier)
    *   `BankConnectionId` (Reference to the source)
    *   `ImportDate`
    *   `Status` (Value Object: `ImportStatus` with values `PendingReview`, `InProgress`, `Completed`)
    *   A collection of `StagedTransaction` entities.
*   **Entities (within the aggregate):**
    *   `StagedTransaction`: Represents a raw, unconfirmed transaction from the bank feed.
        *   **Properties:** `RawText`, `Date`, `Amount`, `PotentialDuplicates` (list of `TransactionId`s), `MatchStatus` (`NeedsReview`, `Matched`, `Approved`).
*   **Behaviors (Methods on the `ImportSession` Root):**
    *   `identifyMatches(allExistingTransactions)`: A crucial first step. This method uses the rules you defined (amount, date ±2 days, fuzzy description matching) to populate the `PotentialDuplicates` list for each `StagedTransaction`.
    *   `approveTransaction(stagedTxId, category, splits)`: The user confirms a new transaction. This behavior creates a new `Transaction` in the main ledger and marks the `StagedTransaction` as `Approved`.
    *   `mergeTransaction(stagedTxId, existingTxId)`: The user confirms a duplicate. This behavior merges the data (preserving user-entered categories from the existing transaction) and marks the `StagedTransaction` as `Approved`.
    *   `completeSession()`: Finalizes the import process once all staged transactions have been reviewed.

#### New Aggregate: `CategorizationRule`

This aggregate models the user's desire for automation, creating a library of rules that can be applied to new transactions.

*   **Aggregate Root:** `CategorizationRule`
*   **Properties:**
    *   `RuleId` (Identifier)
    *   `UserId`
    *   `Priority` (Integer, to resolve conflicts)
    *   A collection of `Condition` Value Objects.
    *   An `Action` Value Object.
*   **Value Objects:**
    *   `Condition`: Represents one piece of logic (e.g., `Description contains 'Walmart'`, `Amount > 100`, `AccountType is 'CreditCard'`).
    *   `Action`: The outcome of the rule (e.g., `SetCategoryTo('Groceries')`, `AddTag('Reimbursable')`).

#### New Domain Service: `RuleEngine`

This service contains the logic for applying the `CategorizationRule`s. It's a service because the logic operates across the collection of all rules and is stateless.

*   **Methods:**
    *   `applyRules(transaction)`: Takes a newly created transaction, retrieves all of the user's `CategorizationRule`s, evaluates them based on priority, and applies the action from the first matching rule.
    *   If multiple rules with the same priority match (a conflict), it can flag the transaction for manual review, as you specified.

#### New Aggregate: `AccountingPeriod`

This aggregate makes "closing the books" a first-class concept, enforcing the hard immutability you required.

*   **Aggregate Root:** `AccountingPeriod`
*   **Properties:**
    *   `PeriodId` (Identifier)
    *   `UserId`
    *   `PeriodDate` (e.g., "2025-10-01" for October 2025)
    *   `Status` (Value Object: `PeriodStatus` with values `Open`, `Closed`).
*   **Behaviors (Methods on the `AccountingPeriod` Root):**
    *   `close()`: This is a critical workflow.
        1.  It queries the state of all `Account`s to ensure they have been reconciled up to the end of this period.
        2.  If the reconciliation prerequisite is met, it changes its `Status` to `Closed`.
        3.  The system will now globally prevent any edits, creations, or deletions of transactions that fall within this period's date range.

### Updated Ubiquitous Language

| Term | Definition |
| :--- | :--- |
| **Account** | A financial container (e.g., checking, credit card) holding a `ClearedBalance` and a `CurrentBalance`. Has a status (`Active`, `Closed`). |
| **Transaction** | A record of a financial event from a bank. It has a `Status` (`Pending`, `Posted`, `Void`) and contains one or more `Splits`. |
| **Split** | A user-defined portion of a `Transaction` assigned to a specific `Category`. The sum of splits must equal the parent `Transaction` amount. |
| **Transfer** | A high-level operation that moves a specific `Amount` between a `SourceAccount` and a `DestinationAccount`, creating two linked transactions. |
| **Reconciliation** | A formal process of matching transactions in an `Account` against a bank statement, resulting in a locked record with a specific `EndingBalance`. |
| **Cleared Balance** | The account balance calculated using only `Posted` transactions. This balance should match your bank's official balance. |
| **Current Balance** | The account balance including both `Posted` and `Pending` transactions, showing the user's immediate financial position. |

### Visualizing the Relationships

```mermaid
graph TD
    subgraph Core Ledger
        A[Account]
        T[Transaction]
        R[Reconciliation]
    end

    subgraph Data Management & Automation
        IS[ImportSession]
        CR[CategorizationRule]
        RE[RuleEngine]
    end

    subgraph Period & Currency Management
        AP[AccountingPeriod]
        TR[Transfer]
        FX[CurrencyExchangeService]
    end

    IS --"Creates"--> T
    RE --"Applies rules to"--> T
    CR --"Is used by"--> RE
    AP --"Locks"--> T
    R --"Is a prerequisite for"--> AP
    TR --"Creates two linked"--> T
    FX --"Provides rates for"--> TR

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style T fill:#f9f,stroke:#333,stroke-width:2px
    style R fill:#f9f,stroke:#333,stroke-width:2px
    style IS fill:#ccf,stroke:#333,stroke-width:2px
    style CR fill:#cfc,stroke:#333,stroke-width:2px
    style AP fill:#f8c,stroke:#333,stroke-width:2px
    style TR fill:#f8c,stroke:#333,stroke-width:2px
```