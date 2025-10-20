### Domain Model for "Budgeting & Planning"

#### The `Budget` Aggregate

The `Budget` is not a passive container for limits. It is an active workspace for financial allocation, enforcing the primary rule of ZBB: Income minus Allocations must equal zero.

*   **Aggregate Root:** `Budget`
*   **Properties:**
    *   `BudgetId` (Identifier)
    *   `UserId`
    *   `BudgetPeriod` (Value Object: e.g., "October 2025")
    *   **`AmountToBeBudgeted`** (Value Object: `Money`) - This is the central, calculated property. It represents `ActualIncome` minus `TotalAllocated`.
    *   A collection of `PlannedIncome` entities.
    *   A collection of `BudgetCategory` entities.
    *   A collection of `CategoryTransfer` entities (the audit trail for reallocating funds).
*   **Behaviors (Key Methods):**
    *   `recordIncome(amount)`: Triggered by an `IncomeTransactionAdded` event. This increases the `AmountToBeBudgeted`.
    *   `allocateFunds(categoryId, amount)`: Assigns money from `AmountToBeBudgeted` to a specific category. This action decreases `AmountToBeBudgeted`.
    *   `transferFundsBetweenCategories(sourceCategoryId, destinationCategoryId, amount, memo)`: The formal process for mid-month adjustments. It creates a `CategoryTransfer` record and updates the allocations of both categories, but does *not* change `AmountToBeBudgeted`.
    *   `finalizePeriod()`: A critical end-of-month process. It calculates the rollover amounts for all relevant categories and prepares the starting state for the next budget period.

#### The `BudgetCategory` Entity (Detailed Model)

This entity now has significant internal logic and configuration.

*   **Entity:** `BudgetCategory`
*   **Configuration Properties:**
    *   `CategoryId` (Identifier)
    *   `Name`
    *   `IsRolloverEnabled` (Boolean) - Defines if this is a standard category or a "sinking fund."
    *   `LinkedGoalId` (Optional Identifier) - Explicitly links this category to a `Goal`.
*   **Financial Properties for the Period:**
    *   `AllocatedAmount` (The money assigned from `AmountToBeBudgeted` this period).
    *   `RolloverAmount` (The surplus or deficit carried over from the previous period).
    *   `AmountSpent` (Updated by listening to `ExpenseTransactionAdded` events).
*   **Calculated Property:**
    *   **`AvailableAmount`**: This is the most important number the user sees for a category. The formula is `(AllocatedAmount + RolloverAmount) - AmountSpent`.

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

### Summary of the Workflow (Bringing it all together)

1.  **Start of Month:** The user creates a new `Budget` for October, either from a `BudgetTemplate` or by copying September's budget.
2.  **Income:** The user adds `PlannedIncome` (e.g., two paychecks). When an actual income transaction arrives, `AmountToBeBudgeted` increases.
3.  **Allocation (The "Budgeting" part):** The user allocates the `AmountToBeBudgeted` to zero by assigning funds to various `BudgetCategory`s (including those for Sinking Funds and Goals).
4.  **Spending:** As expense transactions occur during the month, the `AmountSpent` and `AvailableAmount` for each category are updated in real-time.
5.  **Adjusting:** An unexpected expense occurs. The user performs a `CategoryTransfer` to move funds from "Entertainment" to "Car Maintenance". The `AvailableAmount` for both categories updates, but `AmountToBeBudgeted` is unaffected.
6.  **End of Month:** The `finalizePeriod` process runs. For a category with rollover enabled and $50 left in `AvailableAmount`, that $50 becomes the `RolloverAmount` for November's budget.
