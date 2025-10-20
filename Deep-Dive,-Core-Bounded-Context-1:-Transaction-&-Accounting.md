### Core Bounded Context 1: Transaction & Accounting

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
