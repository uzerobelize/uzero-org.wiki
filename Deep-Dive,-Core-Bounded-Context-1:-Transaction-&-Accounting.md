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

### Updated Ubiquitous Language

| Term | Definition |
| :--- | :--- |
| **Account** | A financial container (e.g., checking, credit card) holding a `ClearedBalance` and a `CurrentBalance`. Has a status (`Active`, `Closed`). |
| **Transaction** | A record of a financial event from a bank. It has a `Status` (`Pending`, `Posted`, `Void`) and contains one or more `Splits`. |
| **Split** | A user-defined portion of a `Tr### Core Bounded Context 1: Transaction & Accounting

**Purpose:** To be the system of record for all financial movements. It provides a historically accurate ledger of everything that has happened with a user's money.

#### Aggregate 1: `Account`

This is the central aggregate of this context. A transaction cannot exist without an account. The `Account` aggregate ensures the integrity of all financial movements related to a single real-world account (e.g., a checking account, a credit card).

*   **Aggregate Root:** `Account`
    *   **Properties:**
        *   `AccountId` (Unique Identifier)
        *   `UserId` (Reference to the owner)
        *   `AccountDetails` (Value Object)
        *   `Balance` (Value Object: `Money`)
        *   A collection of `Transaction` entities.

*   **Entities (within the aggregate):**
    *   `Transaction`
        *   **Properties:** `TransactionId`, `Date`, `Description`, `Amount` (Value Object: `Money`), `Type` (Value Object: `TransactionType`), `Category` (Value Object).

*   **Value Objects:**
    *   `Money`: A crucial value object to avoid floating-point inaccuracies and ambiguity.
        *   **Properties:** `Amount` (Decimal), `Currency` (e.g., "USD", "EUR").
    *   `AccountDetails`: Describes the account.
        *   **Properties:** `Name` (e.g., "Chase Checking"), `AccountNumber` (masked), `AccountType` (e.g., `CHECKING`, `SAVINGS`, `CREDIT_CARD`).
    *   `TransactionType`: An enum-like object.
        *   **Values:** `INCOME`, `EXPENSE`, `TRANSFER`.
    *   `Category`: Represents a user-defined spending category.
        *   **Properties:** `Name` (e.g., "Groceries", "Utilities").

*   **Invariants (Business Rules Enforced by the `Account` Aggregate):**
    1.  The `Account` balance must **always** equal the sum of all its `Transaction` amounts.
    2.  A `Transaction` must belong to a single `Account`.
    3.  A `Transaction` amount cannot be zero.
    4.  For credit card `Account` types, the balance is typically expected to be zero or negative. For checking/savings, it should not go below zero unless an overdraft feature is modeled.

*   **Behaviors (Methods on the `Account` Root):**
    *   `addTransaction(description, amount, type, category, date)`: This is the only way to create a new transaction. The method creates the `Transaction` entity, adds it to its internal collection, and updates its own `Balance`. This single operation ensures the invariants are maintained.
    *   `updateTransactionDetails(transactionId, newDescription, newCategory)`: Finds a specific transaction within its collection and updates its details.
    *   `removeTransaction(transactionId)`: Removes a transaction and updates the balance accordingly.

#### Domain Events Published by this Context:

*   `TransactionAdded`: Published when a new transaction is successfully added. This is crucial for other contexts (like Budgeting) to react to. It contains details like `AccountId`, `TransactionId`, `Amount`, `Category`, and `Date`.
*   `TransactionCategorized`: Published when a transaction's category is assigned or changed.
*   `AccountOverdrawn`: Published if an account's balance drops below a certain threshold.

#### Repository Interface:

*   `IAccountRepository`
    *   `getById(accountId)`: Retrieves a single `Account` aggregate.
    *   `save(account)`: Persists the entire `Account` aggregate (including all its transactions) in a single atomic operation.
ansaction` assigned to a specific `Category`. The sum of splits must equal the parent `Transaction` amount. |
| **Transfer** | A high-level operation that moves a specific `Amount` between a `SourceAccount` and a `DestinationAccount`, creating two linked transactions. |
| **Reconciliation** | A formal process of matching transactions in an `Account` against a bank statement, resulting in a locked record with a specific `EndingBalance`. |
| **Cleared Balance** | The account balance calculated using only `Posted` transactions. This balance should match your bank's official balance. |
| **Current Balance** | The account balance including both `Posted` and `Pending` transactions, showing the user's immediate financial position. |

### Visualizing the Relationships

```mermaid
graph TD
    subgraph Account Aggregate
        A[Account]
        T[Transaction]
        TS[TransactionSplit]
        A --"Contains many"--> T
        T --"Contains many"--> TS
    end

    subgraph Transfer Aggregate
        TR[Transfer]
    end

    subgraph Reconciliation Aggregate
        R[Reconciliation]
    end

    TR --"Creates/Manages"--> T
    R --"Locks and references"--> T

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style TR fill:#ccf,stroke:#333,stroke-width:2px
    style R fill:#cfc,stroke:#333,stroke-width:2px
```