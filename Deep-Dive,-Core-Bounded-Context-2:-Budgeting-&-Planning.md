### Domain Model for "Budgeting & Planning"

#### The `Budget` Aggregate

The `Budget` is not a passive container for limits. It is an active workspace for financial allocation, enforcing the primary rule of ZBB: Income minus Allocations must equal zero.
#### The `Budget` Aggregate (Mature & Collaborative)
*   **Aggregate Root:** `Budget`
*   **Properties:**
    *   A collection of `Member` Value Objects (`{UserId, PermissionLevel}`).
    *   `Name` (e.g., "Family Monthly Budget")
    *   `BudgetId` (Identifier)
    *   `UserId`
    *   `ParentBudgetId` (Optional, links a Weekly budget to a Monthly one).
    *   `BudgetPeriod` (Value Object, now includes `Cadence`: `Weekly`, `Monthly`, `Annual`).
    *   **`AmountToBeBudgeted`** (Value Object: `Money`) - This is the central, calculated property. It represents `ActualIncome` minus `TotalAllocated`.
    *   A collection of `PlannedIncome` entities.
    *   A collection of `BudgetCategory` entities.
    *   A collection of `CategoryTransfer` entities (the audit trail for reallocating funds).
*   **Behaviors (Key Methods):**
    *   `coverOverspending(overspentCategoryId, sourceCategoryId, amount)`: A formal, explicit action to resolve a negative category balance. This is a specialized form of `transferFunds`.
    *   `recordIncome(amount)`: Triggered by an `IncomeTransactionAdded` event. This increases the `AmountToBeBudgeted`.
    *   `allocateFunds(categoryId, amount)`: Assigns money from `AmountToBeBudgeted` to a specific category. This action decreases `AmountToBeBudgeted`.
    *   `transferFundsBetweenCategories(sourceCategoryId, destinationCategoryId, amount, memo)`: The formal process for mid-month adjustments. It creates a `CategoryTransfer` record and updates the allocations of both categories, but does *not* change `AmountToBeBudgeted`.
    *   `finalizePeriod()`: A critical end-of-month process. It calculates the rollover amounts for all relevant categories and prepares the starting state for the next budget period. Includes logic to roll up its final numbers to a `ParentBudget` if one exists.
*   **Invariants (Key Business Rules):**
    *   The period cannot be finalized if any `BudgetCategory` has a state of `Overspent`.
    *   The `AmountToBeBudgeted` must be zero before the period can be finalized.

#### The `BudgetCategory` Entity (Detailed Model)

This entity now has significant internal logic and configuration.

*   **Entity:** `BudgetCategory`
*   **Configuration Properties:**
    *   `CategoryId` (Identifier)
    *   `Name`
    *   `IsRolloverEnabled` (Boolean) - Defines if this is a standard category or a "sinking fund."
    *   `LinkedGoalId` (Optional Identifier) - Explicitly links this category to a `Goal`.
*   **Financial Properties for the Period:**
    *   `State` (Value Object: `CategoryState` with values `Funded`, `Underfunded`, **`Overspent`**).
    *   `AllocatedAmount` (The money assigned from `AmountToBeBudgeted` this period).
    *   `RolloverAmount` (The surplus or deficit carried over from the previous period).
    *   `AmountSpent` (Updated by listening to `ExpenseTransactionAdded` events).
*   **Calculated Property:**
    *   **`AvailableAmount`**: This is the most important number the user sees for a category. The formula is `(AllocatedAmount + RolloverAmount) - AmountSpent`.
*   **How State is Managed:**
    *   The `recordSpending` method, when it processes a new transaction, is responsible for checking if `AvailableAmount` has dropped below zero. If it has, it updates its own `State` to `Overspent` and publishes a **`CategoryOverspent`** domain event.
    *   The `Budget` aggregate listens for this event to know that it is in an un-finalizable state until the overspending is covered.
#### Handling Credit Card Overspending (A Cross-Context Process)

Rules for credit card overspending are a perfect example of a process that crosses bounded context boundaries.

1.  **Event:** A `TransactionAdded` event is fired from the "Transaction & Accounting" context for a credit card purchase that exceeds the `AvailableAmount` in its corresponding `BudgetCategory`.
2.  **Budget Context Reaction:**
    *   The `BudgetCategory` state changes to `Overspent`.
    *   A **`CreditCardOverspendingOccurred`** event is published by the Budgeting context. This event contains the amount of the overspending.
3.  **Application Service Logic (The "Saga"):**
    *   A process manager (or Saga) listens for this event.
    *   It then issues a command back to the `Budget` aggregate: `increaseCreditCardPaymentAllocation(amount)`.
    *   This automatically increases the `AllocatedAmount` for the user's "Credit Card Payment" category, ensuring the new debt is budgeted for. The cash-based `AmountToBeBudgeted` is reduced to cover this new "job."

#### New Aggregate: `DeferredIncomePool`

This aggregate explicitly models the "aging your money" strategy for users with variable income.

*   **Aggregate Root:** `DeferredIncomePool`
*   **Properties:**
    *   `DeferredIncomePoolId` (Identifier, typically one per user)
    *   `UserId`
    *   `CurrentBalance` (Value Object: `Money`) - The total amount of income received but held for a future budget.
*   **Behaviors:**
    *   `addIncome(amount)`: Increases the balance. This is called when a user explicitly allocates new income to this pool.
    *   `releaseForBudgeting(period)`: At the start of a new budget period, this method is called. It moves its entire `CurrentBalance` into the new `Budget`'s `AmountToBeBudgeted` and resets itself to zero. This is a key part of the `finalizePeriod` process.

#### The `Goal` Aggregate (As a Listener)

The `Goal` aggregate remains structurally simple, but its interaction with the `Budget` context is now clearly defined.

*   **Aggregate Root:** `Goal`
*   **How it's Funded:**
    1.  The `Budget` aggregate's `allocateFunds` method is called on a category with a `LinkedGoalId`.
    2.  The `Budget` aggregate publishes a **`GoalContributionAllocated`** domain event, containing the `GoalId` and the `amount`.
    3.  The `Goal` aggregate's application service listens for this event.
    4.  Upon receiving the event, it calls the `makeContribution` method on the corresponding `Goal` aggregate.
    *   This event-driven approach keeps the aggregates decoupled while ensuring they are eventually consistent.

#### New Aggregate: `BudgetTemplate`

As requested, this provides a reusable blueprint for creating budgets, separate from the monthly operational `Budget`.

*   **Aggregate Root:** `BudgetTemplate`
*   **Properties:**
    *   `TemplateId` (Identifier)
    *   `UserId`, `Name`
    *   A collection of `TemplateCategory` items (e.g., Category Name: "Groceries", Default Allocation: $500).

---

### Updated Ubiquitous Language

| Term | Definition |
| :--- | :--- |
| **To Be Budgeted** | The central pool of money available to be assigned a job. It is calculated as `ActualIncome - TotalAllocations`. |
| **Allocation** | The act of assigning money from "To Be Budgeted" to a specific `BudgetCategory`. |
| **Available Amount** | The true spendable balance of a category, calculated as `(Allocated + Rollover) - Spent`. |
| **Rollover** | An optional, per-category setting that carries the `AvailableAmount` (positive or negative) into the next budget period. |
| **Sinking Fund** | A user-recognized term for a `BudgetCategory` that has rollover enabled, used for saving for large, non-monthly expenses. |
| **Category Transfer** | A formal, audited action of moving already-allocated funds from one category to another during a budget period. |
| **Goal Funding** | The process of linking a `BudgetCategory` to a `Goal` so that allocating money to the category automatically contributes to the goal. |
| **Budget Cadence** | The time horizon of a budget (`Weekly`, `Monthly`, `Annual`). Budgets can be nested (e.g., Weekly within Monthly). |
| **Overspending** | A state that occurs when a category's `AvailableAmount` drops below zero. Must be resolved by `Covering` it. |
| **Covering** | The explicit user action of moving funds from another category to resolve an `Overspent` category, bringing its balance back to zero. |
| **Deferred Income** | Income received in the current period that is intentionally held in a pool to be used for a future budget period. Essential for variable income planning. |
| **Budget Member** | A user who has been granted access to a shared budget, with a specific `PermissionLevel` (`Owner`, `Editor`, `Viewer`). |


### Summary of the Workflow (Bringing it all together)

1.  **Start of Month:** The user creates a new `Budget` for October, either from a `BudgetTemplate` or by copying September's budget.
2.  **Income:** The user adds `PlannedIncome` (e.g., two paychecks). When an actual income transaction arrives, `AmountToBeBudgeted` increases.
3.  **Allocation (The "Budgeting" part):** The user allocates the `AmountToBeBudgeted` to zero by assigning funds to various `BudgetCategory`s (including those for Sinking Funds and Goals).
4.  **Spending:** As expense transactions occur during the month, the `AmountSpent` and `AvailableAmount` for each category are updated in real-time.
5.  **Adjusting:** An unexpected expense occurs. The user performs a `CategoryTransfer` to move funds from "Entertainment" to "Car Maintenance". The `AvailableAmount` for both categories updates, but `AmountToBeBudgeted` is unaffected.
6.  **End of Month:** The `finalizePeriod` process runs. For a category with rollover enabled and $50 left in `AvailableAmount`, that $50 becomes the `RolloverAmount` for November's budget.

### "Budgeting & Planning" Context - High-Contrast Diagram

```mermaid
graph TD
    subgraph Core Aggregates
        B[Budget]
        G[Goal]
        BT[BudgetTemplate]
        DIP[DeferredIncomePool]
    end

    subgraph Budget Internal Components
        BP[BudgetPeriod]
        BM[Member]
        PI[PlannedIncome]
        BC[BudgetCategory]
        CT[CategoryTransfer]
    end

    subgraph Goal Internal Components
        GC[Contribution]
    end

    subgraph Value Objects & Enums
        M[Money]
        P[PermissionLevel]
        CS[CategoryState]
        CAD[Cadence]
    end

    %% Relationships within the Budget Aggregate
    B --"Has one"--> BP
    B --"Has many"--> BM
    B --"Has many"--> PI
    B --"Has many"--> BC
    B --"Has many"--> CT

    %% Relationships to External Aggregates
    BT --"Used to create"--> B
    DIP --"Funds the"--> B

    %% Internal Component Relationships
    BM --"Uses enum"--> P
    BP --"Uses enum"--> CAD
    BC --"Links to (optional)"--> G
    BC --"Has a"--> CS
    BC --"Uses"--> M
    PI --"Uses"--> M
    CT --"Uses"--> M

    %% Relationships within the Goal Aggregate
    G --"Has many"--> GC
    GC --"Uses"--> M

    %% High-Contrast Styling
    style B fill:#f0f0f0,stroke:#000,stroke-width:2px
    style G fill:#f0f0f0,stroke:#000,stroke-width:2px
    style BT fill:#f0f0f0,stroke:#000,stroke-width:2px
    style DIP fill:#f0f0f0,stroke:#000,stroke-width:2px

    style BP fill:#ffffff,stroke:#333,stroke-width:1px
    style BM fill:#ffffff,stroke:#333,stroke-width:1px
    style PI fill:#ffffff,stroke:#333,stroke-width:1px
    style BC fill:#ffffff,stroke:#333,stroke-width:1px
    style CT fill:#ffffff,stroke:#333,stroke-width:1px
    style GC fill:#ffffff,stroke:#333,stroke-width:1px
```