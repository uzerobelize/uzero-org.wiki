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


### Workflow 7: Managing the Budget Structure (Template and Categories)

*   **Goal:** To modify the foundational structure of a budget (the categories and their properties) to reflect changes in a user's life.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedEditCategories`: The user decides their current category list is outdated or needs additions.
*   **Main Steps:**
    1.  The user navigates to a central "Manage Categories" or "Edit Budget Template" screen.
    2.  The user chooses an action:
        *   **Add Category:** User provides a `Name`, sets the `IsRolloverEnabled` flag, and can optionally link it to a `Goal`.
        *   **Edit Category:** User changes the name or rollover setting of an existing category.
        *   **Delete Category:** The system performs a check. If the category has been used in the current *active* budget (i.e., has money allocated or spent), deletion is prevented. The user is instructed to move all funds out of the category first using a `CategoryTransfer`. This maintains the integrity of the active budget.
        *   **Reorder/Group Categories:** User can drag and drop categories into a custom order or group them (e.g., a "Housing" group containing "Rent," "Utilities," "Insurance").
*   **Emitted Domain Event(s):**
    *   **`BudgetStructureChanged`**: A high-level event indicating that the template has been modified.
    *   **`BudgetCategoryAdded`**: Contains the details of the new category.
    *   **`BudgetCategoryRemoved`**: Contains the ID of the removed category.
    *   **`BudgetCategoryUpdated`**: Contains the details of the modified category.

### Workflow 8: Creating and Managing a Financial Goal

*   **Goal:** To define, track, and modify a long-term financial savings target.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedCreateGoal`: The user decides to start saving for something specific.
*   **Main Steps:**
    1.  The user navigates to the "Goals" section of the application.
    2.  The user provides the details for a new `Goal`: `Name` ("Vacation to Italy"), `TargetAmount` ($5,000), and an optional `TargetDate`.
    3.  The system creates the new `Goal` aggregate with a `CurrentAmount` of zero.
    4.  **Crucial UX Step:** The system can then prompt the user: "Would you like to create a new 'Vacation to Italy' budget category to fund this goal?" If the user agrees, this triggers the `BudgetCategoryAdded` event and automatically creates the link between the two.
    5.  To edit a goal, the user can change the `Name`, `TargetAmount`, or `TargetDate`.
    6.  To delete/archive a goal, the system checks if `CurrentAmount` is greater than zero. If so, it forces the user to reallocate the contributed funds (e.g., move them back to `AmountToBeBudgeted` or to another goal) before archiving.
*   **Emitted Domain Event(s):**
    *   **`GoalCreated`**: Signals a new savings goal exists. Contains `GoalId`, `TargetAmount`, etc.
    *   **`GoalTargetUpdated`**: Fired when the user changes the target amount or date.
    *   **`GoalArchived`**: Fired when a goal is completed or abandoned, preserving its history.

### Workflow 9: Generating a Budget Report or Forecast

*   **Goal:** To analyze past performance and forecast future trends to gain financial insight.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserNavigatedToReports`: The user wants to understand their financial habits.
*   **Main Steps:**
    1.  The user selects a report type (e.g., "Spending by Category," "Income vs. Expense," "Net Worth Over Time").
    2.  The user selects the parameters, primarily the `Date Range`.
    3.  A "Reporting Service" (likely a separate read-side component in a CQRS pattern) queries the historical data from all `BudgetPeriodFinalized` events and associated transactions.
    4.  The service aggregates this data into a summary format (e.g., total and average spending per category over the last 6 months).
    5.  The system presents the data to the user in a visual format (chart, table).
    6.  For forecasting, the system could use the historical average spending to project future budget needs.
*   **Emitted Domain Event(s):**
    *   This is a **read-only workflow**. It is a *consumer* of historical domain events (like `BudgetPeriodFinalized`, `FundsAllocatedToCategory`, `BudgetSpendingRecorded`) but does not emit new domain events itself, as it doesn't change the state of the domain.

### Workflow 10: Managing Budget Collaboration (Inviting/Removing Members)

*   **Goal:** To securely share a budget with a partner or family member and manage their access level.
*   **Actor(s):** Budget Owner.
*   **Triggering Event(s):**
    *   `UserClickedShareBudget`: The budget `Owner` decides to invite someone to collaborate.
*   **Main Steps:**
    1.  The `Owner` enters the email address of the person they wish to invite.
    2.  The `Owner` selects a `PermissionLevel` for the new member (`Editor` or `Viewer`).
    3.  The system adds a new `Member` to the `Budget` aggregate's member list with a status of "Pending" and sends an invitation email.
    4.  The invitee clicks a link in the email and accepts the invitation.
    5.  The system updates the `Member`'s status to "Active." The new member can now see the budget according to their permission level.
    6.  To remove a member, the `Owner` clicks "Remove" next to their name. The system removes the `Member` from the budget's list, immediately revoking access.
*   **Emitted Domain Event(s):**
    *   **`BudgetMemberInvited`**: Contains `BudgetId`, `InviteeEmail`, `PermissionLevel`.
    *   **`BudgetMemberJoined`**: Fired when the invitee accepts. Contains `BudgetId`, `UserId`.
    *   **`BudgetMemberRemoved`**: Fired when an owner revokes access. Contains `BudgetId`, `UserId`.
    *   **`BudgetMemberPermissionsUpdated`**: Fired if an owner changes a member's role (e.g., from Viewer to Editor).

### Workflow 11: Planning a Debt Paydown Strategy

*   **Goal:** To create a formal, trackable plan for paying down a specific debt (like a credit card or student loan), beyond just budgeting for the minimum payment.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedCreateDebtPlan`: The user decides to actively focus on reducing a specific liability.
*   **Main Steps:**
    1.  This workflow is modeled as a specialized type of `Goal`. The user navigates to the "Goals" section and selects "Create a new Debt Paydown Plan."
    2.  The user selects the corresponding `Account` from the "Transaction & Accounting" context (e.g., "Chase Sapphire Credit Card"). The system pulls in the current balance of that account as the starting point.
    3.  The user defines their strategy:
        *   **Target:** The target is implicitly a balance of $0. The `TargetAmount` is the current debt balance.
        *   **Contribution Strategy:** The user specifies their planned monthly payment, which is often more than the minimum due (e.g., "I will pay $400 every month").
    4.  The system creates a `Goal` aggregate with a `GoalType` of `DEBT_PAYDOWN`.
    5.  **Crucial Step:** The system prompts the user, "To fund this plan, you need to budget for it. Would you like to set the 'Chase Sapphire Payment' budget category's allocation to $400 each month?"
    6.  If the user agrees, a recurring allocation is set up in their `BudgetTemplate`, formalizing the plan.
    7.  Progress is tracked by the actual payments made to the debt account. When a payment transaction is recorded, the `Goal`'s `CurrentAmount` (representing progress) increases, and the remaining debt decreases.
*   **Emitted Domain Event(s):**
    *   **`DebtPaydownPlanCreated`**: A specialized version of `GoalCreated`, signaling a new liability-focused plan exists.
    *   **`DebtPaydownContributionMade`**: Fired when a payment is made towards the debt, allowing for progress tracking and visualizations (e.g., "You've paid off 25% of your goal!").

### Workflow 12: Performing a "What-If" Scenario Analysis

*   **Goal:** To allow a user to explore the financial impact of a major life change (e.g., a new job, rent increase) without altering their actual, live budget.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedCreateScenario`: The user wants to experiment with a hypothetical budget.
*   **Main Steps:**
    1.  The user navigates to a "Scenarios" or "Planning" area.
    2.  The user gives the scenario a name (e.g., "New Job Offer," "Moving Downtown").
    3.  The system creates a temporary, non-persistent *copy* of their current `BudgetTemplate` and latest `Budget` state. This copy is a "sandbox" or "draft" budget.
    4.  The user can now freely modify this draft budget:
        *   Change income amounts (e.g., increase salary in the "New Job Offer" scenario).
        *   Change expense allocations (e.g., increase "Rent" allocation in the "Moving Downtown" scenario).
        *   Add or remove categories to see the impact.
    5.  As the user makes changes, the system provides real-time feedback on the impact, such as "With this new salary and rent, you would have an additional $350 per month available for goals."
    6.  The user can save this scenario for later review, but it never affects their live transaction ledger or actual budget.
    7.  Optionally, if the user decides to proceed with the change in real life, they can click "Apply this scenario to my live budget," which would then update their actual `BudgetTemplate`.
*   **Emitted Domain Event(s):**
    *   This workflow primarily operates on temporary data, so it might not emit traditional domain events that affect the core state. However, it would emit application-level events:
    *   `BudgetScenarioCreated`: Signals a new sandbox budget has been created.
    *   `BudgetScenarioApplied`: A critical event fired *only* when the user chooses to make the hypothetical changes real, which then triggers the standard `BudgetStructureChanged` events.

### Workflow 13: Archiving or Resetting the Entire Budget

*   **Goal:** To handle the long-term lifecycle of a user's budget, allowing for a fresh start or the preservation of historical data without cluttering the active view.
*   **Actor(s):** User.
*   **Triggering Event(s):**
    *   `UserClickedArchiveBudget`: The user has a major life change (e.g., marriage, graduation) and wants to start over with a clean slate.
    *   `UserAccountBecameDormant`: A system trigger for a user who hasn't logged in for a very long time.
*   **Main Steps:**
    1.  The user navigates to an "Account Settings" or "Danger Zone" area.
    2.  The user chooses "Archive My Budget."
    3.  The system presents a strong confirmation warning, explaining that all their existing budget periods, categories, and goals will be saved as a read-only historical record, and they will be starting fresh.
    4.  Upon confirmation, the system performs the following actions:
        *   It takes the user's entire collection of `Budget`s, `Goal`s, and the `BudgetTemplate` and flags them as `Archived`.
        *   These archived items are no longer visible in the main UI but can be accessed in a "View History" or "Past Budgets" section for reporting.
        *   The user is then presented with a "clean slate" experience, identical to a new user who is ready to set up their first categories and budget period. This is effectively re-triggering Workflow 1.1 (Onboarding) but for the budgeting context.
*   **Emitted Domain Event(s):**
    *   **`BudgetPlanArchived`**: A major event signifying that a user's entire budgeting history has been preserved and a new plan is beginning. Contains `UserId`, `ArchiveDate`. This is crucial for separating historical data from active data in all future queries.