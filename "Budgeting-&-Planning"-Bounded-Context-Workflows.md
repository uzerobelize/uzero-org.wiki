### Workflow 1: Creating a New Budget Period

*   **Goal:** To establish a new, workable budget for a specific period (e.g., a new month).
*   **Actor(s):** User, System.
*   **Triggering Event(s):**
    *   `UserClickedCreateNewBudget`: The user manually initiates the process.
    *   `NewMonthStarted`: A time-based system event that can prompt the user to create the next budget.
*   **Main Steps:**
    1.  The user is prompted to choose a creation method: "Create from Template" or "Copy Last Month's Budget."
    2.  The user makes a selection.
    3.  The system retrieves the chosen `BudgetTemplate` or the previous `Budget` aggregate.
    4.  A new `Budget` aggregate is created for the new `BudgetPeriod`.
    5.  The system populates the new `Budget` with the `BudgetCategory` structure from the source.
    6.  The system runs the rollover calculation from the *previous* finalized period and populates the `RolloverAmount` for each applicable category in the *new* budget.
    7.  The new `Budget` is persisted and ready for allocation.
*   **Emitted Domain Event(s):**
    *   **`BudgetPeriodCreated`**: Signals that a new budget is ready for use. Contains `BudgetId`, `UserId`, `BudgetPeriod`. This event is crucial for the UI to refresh and display the new, empty budget.

### Workflow 2: Allocating Funds to Categories (The ZBB Ritual)

*   **Goal:** To assign every dollar from the `AmountToBeBudgeted` pool to a specific category, ensuring the budget is fully funded.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserEnteredAllocationAmount`: The user types a value into a category's "allocated" field.
    *   `IncomeTransactionAdded` (from "Transaction & Accounting" context): This event increases the `AmountToBeBudgeted`, prompting the user to allocate the new funds.
*   **Main Steps:**
    1.  The user views the `Budget` with a positive `AmountToBeBudgeted`.
    2.  The user selects a `BudgetCategory` (e.g., "Groceries") and enters an amount to allocate.
    3.  The system calls the `allocateFunds` behavior on the `Budget` aggregate.
    4.  The `Budget` aggregate validates that the allocation amount does not exceed the current `AmountToBeBudgeted`.
    5.  The `AllocatedAmount` for the "Groceries" category is increased, and the `AmountToBeBudgeted` is decreased by the same amount.
    6.  The user repeats this process for all categories until `AmountToBeBudgeted` is zero.
*   **Emitted Domain Event(s):**
    *   **`FundsAllocatedToCategory`**: Fired for each individual allocation. Contains `BudgetId`, `CategoryId`, `AllocatedAmount`. This allows for a real-time UI update and provides a fine-grained audit trail.

### Workflow 3: Reacting to Real-World Spending

*   **Goal:** To have the budget reflect a user's spending in real-time, providing immediate feedback on their plan.
*   **Actor(s):** System.
*   **Triggering Event(s):**
    *   **`TransactionAdded`** (from "Transaction & Accounting" context): This is the primary trigger. A new expense has been recorded.
*   **Main Steps:**
    1.  The Budgeting context's event listener receives the `TransactionAdded` event, which contains the transaction's `Amount`, `Category`, and `Date`.
    2.  The listener identifies the active `Budget` for the transaction's date.
    3.  It finds the corresponding `BudgetCategory` within that `Budget`.
    4.  It calls a behavior on the `Budget` aggregate (e.g., `recordSpending`), which updates the `AmountSpent` for that category.
    5.  The `AvailableAmount` for the category is recalculated (`Allocated + Rollover - Spent`).
    6.  The system checks if the `AvailableAmount` is now negative. If so, the `BudgetCategory`'s state is changed to `Overspent`.
*   **Emitted Domain Event(s):**
    *   **`BudgetSpendingRecorded`**: Signals that a category's spending total has changed. Contains `BudgetId`, `CategoryId`, `NewAmountSpent`, `NewAvailableAmount`.
    *   **`CategoryOverspent`** (Conditional): Emitted *only if* the spending causes the category's `AvailableAmount` to become negative. This is a critical event for triggering alerts and UI changes (e.g., turning the category red).

### Workflow 4: Covering Overspending

*   **Goal:** To rebalance the budget after overspending in one category by moving funds from another, adhering to ZBB principles.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedCoverOverspending`: The user sees a category is in an `Overspent` state and decides to fix it.
*   **Main Steps:**
    1.  The user selects the `Overspent` category.
    2.  The UI prompts the user to select a source `BudgetCategory` with a positive `AvailableAmount`.
    3.  The user enters the amount to move (typically the exact amount of the overspending).
    4.  The system calls the `coverOverspending` (or `transferFundsBetweenCategories`) behavior on the `Budget` aggregate.
    5.  The `Budget` aggregate creates a `CategoryTransfer` record for auditing.
    6.  The `AllocatedAmount` of the source is decreased, and the `AllocatedAmount` of the `Overspent` category is increased.
    7.  The `Overspent` category's `AvailableAmount` becomes zero, and its state is changed back to `Funded`.
*   **Emitted Domain Event(s):**
    *   **`OverspendingCovered`**: A clear signal that the budget's integrity has been restored. Contains `BudgetId`, `SourceCategoryId`, `DestinationCategoryId`, `AmountTransferred`.

### Workflow 5: Funding a Goal

*   **Goal:** To allocate money in the budget in a way that directly progresses a long-term financial goal.
*   **Actor(s):** User, System.
*   **Triggering Event(s):**
    *   This workflow is a special case of Workflow #2 (Allocating Funds). The trigger is the user allocating funds to a `BudgetCategory` that is explicitly linked to a `Goal`.
*   **Main Steps:**
    1.  The user allocates funds to a `BudgetCategory` named "Vacation Fund," which has a `LinkedGoalId`.
    2.  The `Budget` aggregate processes the allocation as usual.
    3.  Because of the link, the `Budget` aggregate also emits a specific event.
    4.  A separate listener (part of the Goal's application service) receives this event.
    5.  The listener finds the corresponding `Goal` aggregate and calls its `makeContribution` method.
*   **Emitted Domain Event(s):**
    *   **`GoalContributionAllocated`**: This is the key output. It acts as the bridge between the two aggregates. Contains `BudgetId`, `GoalId`, `ContributionAmount`. This event ensures the `Goal` aggregate is updated without being tightly coupled to the `Budget` aggregate.

### Workflow 6: Finalizing a Budget Period

*   **Goal:** To formally close the books on a budget period, locking the data and calculating final numbers for the next period.
*   **Actor(s):** User, System.
*   **Triggering Event(s):**
    *   `UserClickedFinalizePeriod`: The user manually decides the month is complete and ready to be closed.
*   **Main Steps:**
    1.  The system runs a series of validation checks against the `Budget`:
        *   Are all `Account`s reconciled for this period? (A query to the "Transaction & Accounting" context).
        *   Are there any categories in an `Overspent` state?
        *   Is the `AmountToBeBudgeted` zero?
    2.  If validation fails, the user is notified of what needs to be fixed.
    3.  If validation passes, the system calls the `finalizePeriod` behavior on the `Budget` aggregate.
    4.  The system calculates the final `RolloverAmount` for all applicable categories.
    5.  The system may also move any funds from the `DeferredIncomePool` into the next month's `AmountToBeBudgeted`.
*   **Emitted Domain Event(s):**
    *   **`BudgetPeriodFinalized`**: Signals that the period is closed and its numbers are now historical. Contains `BudgetId`, `FinalRolloverCalculations`. This can trigger the generation of a "Monthly Summary" report.