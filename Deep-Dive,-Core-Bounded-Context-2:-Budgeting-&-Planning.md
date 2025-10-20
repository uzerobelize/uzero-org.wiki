### Core Bounded Context 2: Budgeting & Planning

**Purpose:** To manage future financial plans. It consumes data about past events (from the Transaction context) to help users stay on track with their financial goals and spending limits.

#### Aggregate 1: `Budget`

This aggregate represents a user's financial plan for a specific period.

*   **Aggregate Root:** `Budget`
    *   **Properties:**
        *   `BudgetId` (Unique Identifier)
        *   `UserId`
        *   `Name` (e.g., "October 2025 Budget")
        *   `BudgetPeriod` (Value Object)
        *   A collection of `BudgetCategory` entities.

*   **Entities (within the aggregate):**
    *   `BudgetCategory`: Represents a single line item in the budget.
        *   **Properties:** `BudgetCategoryId`, `Category` (Value Object), `Limit` (Value Object: `Money`), `AmountSpent` (Value Object: `Money`).

*   **Value Objects:**
    *   `BudgetPeriod`: Defines the time frame for the budget.
        *   **Properties:** `StartDate`, `EndDate`.
    *   `Money`: Same as in the Transaction context.
    *   `Category`: Same as in the Transaction context. This consistency is part of the Ubiquitous Language.

*   **Invariants (Business Rules Enforced by the `Budget` Aggregate):**
    1.  The `AmountSpent` for a `BudgetCategory` cannot be negative.
    2.  The `BudgetPeriod` must have an `EndDate` that is after its `StartDate`.
    3.  A `Category` can only be included once per `Budget`.

*   **Behaviors (Methods on the `Budget` Root):**
    *   `addCategory(category, limit)`: Adds a new spending category to the budget.
    *   `adjustCategoryLimit(categoryId, newLimit)`: Changes the spending limit for an existing category.
    *   `recordSpending(category, amount, transactionDate)`: **Crucial method.** This is triggered by listening to `TransactionAdded` events. It checks if the transaction date falls within the `BudgetPeriod`, finds the corresponding `BudgetCategory`, and updates its `AmountSpent`. It can also emit an event if the limit is exceeded.

#### Aggregate 2: `Goal`

This aggregate represents a long-term financial goal, separate from a monthly budget.

*   **Aggregate Root:** `Goal`
    *   **Properties:** `GoalId`, `UserId`, `Name` (e.g., "Vacation to Italy"), `Target` (Value Object), `CurrentAmount` (Value Object: `Money`), a collection of `Contribution` entities.

*   **Entities (within the aggregate):**
    *   `Contribution`: A record of money being allocated to the goal.
        *   **Properties:** `ContributionId`, `Amount` (VO: `Money`), `Date`.

*   **Value Objects:**
    *   `Target`: Defines the goal's objective.
        *   **Properties:** `TargetAmount` (VO: `Money`), `TargetDate`.
    *   `Money`.

*   **Invariants (Business Rules Enforced by the `Goal` Aggregate):**
    1.  `CurrentAmount` must equal the sum of all `Contribution` amounts.
    2.  A `Contribution` amount must be positive.
    3.  `CurrentAmount` cannot exceed the `TargetAmount`.

*   **Behaviors (Methods on the `Goal` Root):**
    *   `makeContribution(amount, date)`: Adds a new contribution and updates the `CurrentAmount`.
    *   `withdrawContribution(amount, date)`: Allows taking money out of a goal.
    *   `updateTarget(newTargetAmount, newTargetDate)`: Modifies the goal's target.

#### Domain Events Published by this Context:

*   `BudgetCategoryExceeded`: Published when `recordSpending` causes `AmountSpent` to surpass the `Limit`. This can trigger user notifications.
*   `GoalAchieved`: Published when `CurrentAmount` reaches the `TargetAmount`.
*   `GoalContributionMade`: Published whenever a contribution is made, useful for updating UI and reports.

#### Repository Interfaces:

*   `IBudgetRepository`
    *   `getById(budgetId)`
    *   `save(budget)`
*   `IGoalRepository`
    *   `getById(goalId)`
    *   `save(goal)`

By defining the domain model in this level of detail, we provide a clear and robust blueprint for developers. It ensures that business rules are encapsulated within the correct objects and that the core logic of ZeroLedger is protected from external technical concerns.