# Balance Software Development Plan

ECE 49595 SD I, Team 9, Fall 2026

Updated December 8, 2026

Jackson Graff, Hitaesh Saravanarajan, Aishwarya Aswin, and Srikar Mallajosyula

## 1 Project Overview

Balance is an iOS personal finance app that helps college students and young adults manage their spending, build consistent financial habits, and balance financial responsibilities with quality of life. The app combines automatically imported banking activity with budget and savings goal management, financial summaries, and gamification features such as streaks that encourage continued engagement and progress. A conversational SMS agent supports the app by providing timely reminders, answering financial questions, and suggesting affordable products and activities based on each user’s goals and preferences.

## 2 Scope

### 2.1 In Scope

| **ID** | **Name**                                    | **Description and justification**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|--------|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYS-01 | Bank Account Integration                    | The system shall allow users to securely connect supported financial accounts through Plaid and retrieve account balances and transaction activity. This capability provides the financial data needed for personalized guidance and reduces manual tracking. Using an established integration service makes this feasible without requiring the team to develop direct connections to individual banks. Proposal trace: SR-1.                                                                                                                                                         |
| SYS-02 | Budget and Goal Management                  | The system shall allow users to create and update budgets, savings goals, spending priorities, and personal preferences and calculate available discretionary spending based on their financial information and defined obligations. This capability establishes the financial context needed to evaluate purchases and personalize guidance. It is essential because an account balance alone does not show how much a user can spend while meeting their obligations and goals. Proposal trace: SR-2.                                                                                |
| SYS-03 | Conversational SMS Agent                    | The system shall allow users to ask financial questions, receive personalized spending guidance, and update budgets through an SMS conversation. This agent serves as Balance’s primary conversational interface and gives users access to assistance without repeatedly opening the application. Limiting the initial conversational interface to SMS keeps development focused on one messaging channel. Proposal trace: SR-3.                                                                                                                                                       |
| SYS-04 | Proactive Spending Alerts                   | The system shall evaluate newly imported transaction activity against user budgets and goals and send relevant spending alerts or reminders through SMS. This capability helps users recognize potential overspending while they can still adjust their decisions. It directly supports Balance’s goal of providing timely guidance and builds on the banking data and budget information already maintained by the system. Proposal trace: SR-4.                                                                                                                                      |
| SYS-05 | Personalized Affordable Recommendations     | The system shall recommend products, restaurants, activities, or lower-cost alternatives based on a user’s stated interests and financial constraints. This capability connects financial guidance to practical choices and supports users in enjoying discretionary spending while working toward their goals. The initial implementation will focus on responding to user requests and presenting options through the conversational agent, keeping the recommendation workflow manageable. Proposal trace: SR-5.                                                                    |
| SYS-06 | iOS Dashboard and User Controls             | The system shall provide an iOS application where users can review financial summaries, transactions, budgets, goals, and account settings and make supported corrections to their information. This capability gives users visibility into the data behind Balance’s guidance and control over their financial preferences. Focusing the application on summaries and management functions keeps the interface simple and supports the project’s iOS-first scope. Proposal trace: SR-6.                                                                                               |
| SYS-07 | Calendar Integration                        | The system shall allow users to connect a supported calendar and use upcoming events as context for spending reminders and financial guidance. This capability helps Balance account for planned activities that may affect future spending. The initial implementation will focus on reading calendar events with user permission, keeping the integration manageable.                                                                                                                                                                                                                |
| SYS-08 | Location-Based Recommendations              | The system shall use a user-provided or permission-based device location to recommend nearby restaurants and activities that fit the user’s budget and preferences. This capability makes recommendations more useful by connecting affordable options to places the user can realistically visit. It extends the personalized recommendations defined in SYS-05.                                                                                                                                                                                                                      |
| SYS-09 | Financial Habit Streaks                     | The system shall track and display streaks and basic achievements based on defined budget adherence or financial engagement criteria. This capability encourages consistent use and gives users visible feedback on their progress. Limiting initial gamification to streaks and achievements keeps implementation manageable while the team evaluates more involved budget-related gameplay. Proposal trace: Solution Description and Streak and Gamification Interface.                                                                                                              |
| SYS-10 | Secure Onboarding and Permission Management | The system shall allow users to create an account, sign in securely, configure their profile, and manage authorization for financial accounts, calendar access, location access, and SMS messaging. This capability ensures that personal financial information and connected services are associated with the correct user and accessed with their permission. Using established authentication services and platform permission mechanisms makes this feasible within the project’s scope. Proposal trace: Onboarding and Permission Manager and Authentication and Profile Manager. |

### 2.2 Under Evaluation

| **ID** | **Name**                    | **Issue and decision plan**                                                                                                                                                                                                                                                                                                 |
|--------|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYS-11 | Budget Mini-Game            | Stretch goal: The team will prototype a small budget-linked game only after core work. Proceed if the team can implement and test it within two weeks without delaying core integration; otherwise defer it. Streaks remain in scope.                                                                                       |
| SYS-12 | Recurring Expense Detection | Evaluate monthly detection using at least 20 labeled recurring and 20 nonrecurring cases, separate from rule development. Proceed only if recall is at least 90% and the false positive rate (false positives divided by all nonrecurring cases) is at most 10%. Otherwise defer detection or revise the rule.              |
| SYS-13 | Paycheck Cycle Budgeting    | Evaluate paycheck budgeting on at least 10 labeled scenarios including regular and irregular pay, changing dates, and cross-period bills. Proceed only if all calculated amounts match independently computed expected values and the feature can be implemented and tested without delaying core work; otherwise defer it. |

### 2.3 Out of Scope

| **ID** | **Name**                             | **Description and exclusion rationale**                                                                                                                                                                                                                                                                                                                                                                                      |
|--------|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SYS-14 | Android and Web Applications         | Balance will not provide Android or web applications during this project. Development will focus on a native iOS application so the team can complete and test the core features within the available time. Supporting additional platforms would require additional interface development, integration work, and testing.                                                                                                   |
| SYS-15 | Financial Transactions and Purchases | Balance will not transfer money, pay bills, execute trades, or purchase recommended products or activities on behalf of users. The system will retrieve financial information and provide budgeting guidance while users complete financial transactions through external services. Executing transactions would introduce security, authorization, and error-recovery responsibilities beyond the project’s intended scope. |
| SYS-16 | Shared and Organization Budgets      | Balance will not support shared household budgets, joint user workspaces, or financial management for clubs and organizations. The project focuses on individual spending decisions and personal financial habits. Supporting multiple people within one budget would require additional permission models, ownership rules, and coordination features.                                                                      |
| SYS-17 | User Created Reminders               | Balance will not allow users to create custom reminders or schedule arbitrary SMS messages. Proactive alerts will be generated by the system based on spending activity and its effect on budgets or goals. Excluding custom reminders keeps the messaging workflow focused on financial guidance and avoids adding a separate reminder-management feature.                                                                  |

### 2.4 Assumptions

| **ID** | **Assumption**                                                                                                                                             | **Why it matters**                                                                                                                                                                                               |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ASM-01 | Users have a compatible iPhone, internet access, and a phone number capable of sending and receiving SMS messages.                                         | Balance depends on these resources to provide access to the app, synchronize financial information, and support SMS conversations and alerts.                                                                    |
| ASM-02 | Users have at least one financial account supported by Plaid and are willing to authorize access to its balances and transactions.                         | Automatic banking imports provide the financial information used for budgeting and personalized guidance. Users with unsupported accounts may not be able to use the full functionality.                         |
| ASM-03 | Users provide reasonably accurate budgets, savings goals, obligations, and preferences and update them when their circumstances change.                    | Balance’s available-spending calculations and recommendations depend on information that bank transactions alone cannot fully describe. Incomplete or outdated inputs may reduce the usefulness of its guidance. |
| ASM-04 | Users who enable calendar and location features understand that this information supplies context rather than a complete record of their planned spending. | A calendar event does not necessarily involve an expense, and being near a business does not indicate an intention to spend. Balance must combine this context with financial information and user input.        |

### 2.5 Constraints

| **ID** | **External constraint**                                                                                                   | **Effect on scope or design**                                                                                                                                                                                            |
|--------|---------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CON-01 | Development must fit the senior design course schedule and the availability of a four-person student team.                | The team must prioritize the committed core capabilities and limit additional work. Features under evaluation will be included only if their implementation and testing fit the remaining schedule.                      |
| CON-02 | The project has an approximately \$450 operating budget for hosting, messaging, AI services, and other paid dependencies. | The design must account for service costs, limit unnecessary API calls and SMS messages, and use test environments where available. Usage limits and deployment choices must keep operation within the available budget. |
| CON-03 | Plaid, SMS, AI, and search providers impose their own access conditions, usage limits, pricing, and service availability. | Balance must operate within these restrictions and handle delayed, unavailable, or incomplete responses. Available financial institutions and provider access may also limit which integrations can be demonstrated.     |
| CON-04 | Apple controls access to calendar and location data through platform permissions and operating-system restrictions.       | The app must request authorized access and handle denied or revoked permissions. Background processing and context updates must work within the capabilities permitted by iOS.                                           |

## 3 Software Requirements

### 3.1 Functional Requirements

#### FR-01 Bank Account Linking

System Requirement ID: SYS-01

Statement: When a signed-in user completes the Plaid Link flow, the system shall exchange the public token on the backend, store the resulting access token encrypted, and display the linked account names and balances within 30 seconds.

Rationale: Account linking provides the financial information needed for automatic tracking and personalized guidance.

Test Method:

- Use Plaid Sandbox credentials for 10 linking attempts across three institutions.

- Pass if all attempts display the correct account names and balances within 30 seconds, with dollar values matching the provider response to \$0.01.

- Inspect stored records and application network traffic. Pass if the access token is encrypted in storage and never returned to the iOS client.

Supporting Context: A public token is the temporary credential returned by Plaid Link. The backend exchanges it for an access token used to retrieve authorized data. Supported account types are checking, savings, and credit cards.

Tracing Information: SYS-01; proposal SR-1.

Priority: Must Have

#### FR-02 Transaction Synchronization

System Requirement ID: SYS-01

Statement: When transaction updates are available for a connected account, the system shall apply added, modified, and removed transactions without storing duplicate transaction IDs and update the last successful sync time after completing the synchronization.

Rationale: Accurate synchronization prevents duplicated spending and tells users how current their financial information is.

Test Method:

- Use mocked responses containing additions, modifications, removals, and a pending transaction replaced by a posted transaction.

- Replay each update five times.

- Pass if the final records match the expected dataset, no duplicate transaction IDs exist, and the pending-to-posted fixture contains only the posted transaction.

- Pass if the app displays the successful sync time within 60 seconds after completion.

- Simulate a failed sync and verify that the last successful sync time remains unchanged.

Supporting Context: Synchronization uses cursor-based updates. A posted transaction may reference a pending transaction when the provider matches them. All pages of an update must be processed before the sync is considered successful.

Tracing Information: SYS-01; proposal SR-1.

Priority: Must Have

#### FR-03 Budget Goal and Preference Management

System Requirement ID: SYS-02

Statement: While a user is signed in, the system shall allow the user to create, edit, and delete monthly category budgets and savings goals and update spending priorities, expected obligations, and up to 10 interest tags.

Rationale: These inputs provide the personal context needed for budgeting and recommendations.

Test Method:

- Create five budgets, two goals, two obligations, a priority ranking, and three interest tags.

- Edit the saved items, delete one budget and one goal, and relaunch the app.

- Pass if saved values persist, deleted items are absent, and displayed values match backend records.

- Submit a negative financial amount and an eleventh interest tag. Pass if both are rejected without changing saved data.

Supporting Context: Amounts are in USD. Savings goals include a target amount and may include a target date. Obligations include an amount, due date, and payment status. Spending priorities rank budget categories.

Tracing Information: SYS-02; proposal SR-2.

Priority: Must Have

#### FR-04 Available to Spend Calculation

System Requirement ID: SYS-02

Statement: When an account balance, transaction, budget, savings allocation, or obligation changes, the system shall recalculate the user’s available-to-spend amount within 60 seconds according to the calculation rules below.

Rationale: Users need an amount that accounts for both their budget and their remaining financial commitments.

Test Method:

- Create 10 financial fixtures with independently calculated expected results.

- Include a paid obligation, pending-to-posted transaction, completed savings transfer, credit card purchase and payment, and an over-budget case.

- Change each input type.

- Pass if all results match expected values to \$0.01, recalculations finish within 60 seconds, and no commitment or transaction is counted twice.

Supporting Context:

- Available-to-spend is the smaller of:

<!-- -->

- Total remaining discretionary category budget for the current monthly period.

- Funds in designated spending accounts after reserving unpaid obligations and savings contributions still planned for that period.

<!-- -->

- Remaining discretionary budget equals allocated discretionary budget minus counted discretionary spending.

- Designated spending accounts exclude credit cards and savings already set aside.

- Pending withdrawals reduce available funds only when not already reflected in the balance used.

- Paid obligations and completed savings contributions are not reserved again.

- Credit card purchases count toward category spending; credit card payments do not count as additional category spending.

- Credit card amounts due within the period are reserved as unpaid obligations without duplicating an existing obligation.

- Transfers between the user’s accounts are not spending.

- The result may be negative.

Tracing Information: SYS-02; proposal SR-2.

Priority: Must Have

#### FR-05 SMS Affordability Check

System Requirement ID: SYS-03

Statement: When a verified user requests an affordability check for a stated purchase amount and identifiable budget category, the system shall return a Yes, Caution, or No verdict, the category amount that would remain after the purchase, and the current available-to-spend amount.

Rationale: Users can evaluate a spending decision without opening the app.

Test Method:

- Run 30 scripted requests across five financial profiles.

- Pass if all verdicts follow the rules below and all dollar values match independent calculations to \$0.01.

- Submit requests with a missing amount, unclear category, unbudgeted category, and unavailable financial data.

- Pass if the system requests clarification or explains the limitation without issuing an unsupported verdict.

Supporting Context:

- Yes: The purchase fits both the remaining category budget and available-to-spend.

- Caution: The purchase fits available-to-spend but exceeds the remaining category budget.

- No: The purchase exceeds available-to-spend.

- Amounts must be positive.

- Financial calculations come from backend logic. The model interprets the request.

- Replies do not include account numbers or access credentials.

- Without current financial data, the system explains that affordability cannot be determined.

Tracing Information: SYS-03; proposal SR-3.

Priority: Must Have

#### FR-06 SMS Budget and Goal Changes

System Requirement ID: SYS-03

Statement: When a verified user requests a budget or savings-goal amount change by SMS, the system shall restate the interpreted change and apply it only after receiving YES within 10 minutes.

Rationale: Confirmation prevents ambiguous messages from causing unintended changes.

Test Method:

- Submit 15 complete and five ambiguous requests.

- Pass if complete requests receive the correct restatement and ambiguous requests receive clarification questions.

- Verify that no records change before confirmation.

- Pass if YES applies the correct change within 10 seconds, while NO and expired confirmations leave records unchanged.

- Submit a second request before confirming the first. Pass if only the second request can be confirmed.

- Repeat YES after completion and verify that nothing changes again.

Supporting Context: A complete request identifies one existing budget or goal and a valid new amount. Only one request may await confirmation per user. A new request replaces the previous pending request. Completed or expired requests cannot be reused.

Tracing Information: SYS-03; proposal SR-3.

Priority: Must Have

#### FR-07 Budget Threshold Alerts

System Requirement ID: SYS-04

Statement: When an imported transaction causes category spending to cross or reach an unsent 80% or 100% budget threshold, the system shall submit an SMS alert within five minutes, provided proactive SMS alerts are enabled.

Rationale: Timely warnings help users adjust spending before exceeding their budget.

Test Method:

- Use a \$200 category budget and mocked transactions that move spending from 75% to 82%, 90%, and 103%.

- Pass if exactly two alerts are submitted, at 82% and 103%, each within five minutes of processing the triggering transaction.

- Replay the updates and verify that no duplicate alerts are submitted.

- Repeat in a new period and verify that thresholds become eligible again.

- Test a direct jump from 75% to 103%. Pass if only the 100% alert is submitted.

Supporting Context: Each threshold is handled once per category per period. A single update crossing both thresholds produces only the higher-threshold alert and marks both handled. Timing ends when the SMS provider accepts the submission. These are system-generated alerts, not user-created reminders.

Tracing Information: SYS-04; proposal SR-4.

Priority: Must Have

#### FR-08 Recommendation Results

System Requirement ID: SYS-05

Statement: When a verified user requests a recommendation and qualifying options are available, the system shall return one to three options containing a name, a confirmed price or labeled price estimate, and a source link.

Rationale: Recommendations need enough information for users to evaluate and find an option.

Test Method:

- Run 20 requests against mocked search results covering food, activities, and products.

- Pass if each successful response contains one to three options and every option includes the required information.

- Verify that every unconfirmed price is labeled “est.”

- Run five live integration searches and manually verify that links identify the recommended options and support prices described as confirmed.

Supporting Context: An estimate is a price not confirmed by the linked source. Estimated prices are not guarantees of the final purchase cost. Eligibility is determined by FR-17.

Tracing Information: SYS-05; proposal SR-5.

Priority: Must Have

#### FR-09 Financial Dashboard

System Requirement ID: SYS-06

Statement: While a user is signed in, the iOS dashboard shall display linked account balances, up to 20 recent transactions, remaining category budgets, available-to-spend, savings-goal progress, and the last successful sync time.

Rationale: The dashboard gives users a clear view of the information behind Balance’s guidance.

Test Method:

- Seed three accounts, 50 transactions, five budgets, and two goals.

- Compare the dashboard with the backend response.

- Pass if dollar values match to \$0.01, goal progress matches within one percentage point, and the 20 displayed transactions are the most recent.

- Update the backend and refresh the dashboard. Pass if the new values appear.

- Repeat with fewer than 20 transactions and verify that all available transactions appear.

Supporting Context: Transactions are ordered newest first. Goal progress is the saved amount divided by the target amount. Financial data load-time targets are defined in the non-functional requirements.

Tracing Information: SYS-06; proposal SR-6.

Priority: Must Have

#### FR-10 Manual Transaction Corrections

System Requirement ID: SYS-06

Statement: When a signed-in user changes a transaction’s category, display name, or exclude-from-budget flag, the system shall save the correction, update affected financial calculations within 60 seconds, and preserve the correction through later synchronization.

Rationale: Users need to correct classifications without changing their original bank records.

Test Method:

- Correct 12 transactions, including category changes, display-name changes, and exclusions.

- Synchronize modified provider versions of those transactions.

- Pass if every correction remains and financial calculations match independent expected results to \$0.01.

- Inspect external-service requests and verify that no operation attempts to change bank transaction records.

Supporting Context: Corrections are stored as Balance-specific overrides. Excluded transactions do not count toward category spending. Data retrieval and account-connection management calls remain permitted.

Tracing Information: SYS-06; proposal SR-6.

Priority: Must Have

#### FR-11 Calendar Context Collection

System Requirement ID: SYS-07

Statement: When calendar access is granted and the app enters the foreground, the system shall retrieve events occurring within the next 14 days and make their titles, dates, and locations available as guidance context.

Rationale: Upcoming events help Balance provide relevant financial guidance.

Test Method:

- Seed 10 events inside the 14-day window and three outside it.

- Foreground the app and synchronize.

- Pass if all in-window events are available as context and no out-of-window events are included.

- Inspect the transmitted data and verify that notes and attendees are excluded.

Supporting Context: Access is read-only through EventKit. The window begins at synchronization time. Events without a location remain valid. Synchronization does not create or edit calendar events.

Tracing Information: SYS-07; proposal Calendar and Location Context Collector.

Priority: Should Have

#### FR-12 Nearby Recommendation Search

System Requirement ID: SYS-08

Statement: When a verified user requests nearby options and an authorized location report from the last 30 minutes is available, the system shall return qualifying venues within five miles of that location using the recommendation rules in FR-08 and FR-17.

Rationale: Nearby recommendations connect affordable options to places users can realistically visit.

Test Method:

- Use three simulated locations and mocked venues inside and outside the radius.

- Run 15 nearby requests.

- Pass if every returned venue is within five miles, meets the spending limits, and includes the required recommendation information.

- Verify that changing the simulated location changes the eligible venue set.

Supporting Context: Distance is straight-line distance between coordinates. The initial radius is fixed at five miles. Only options with a usable venue location qualify as nearby results.

Tracing Information: SYS-08; proposal SR-5 and location-context capability.

Priority: Should Have

#### FR-13 Streak and Achievement Calculation

System Requirement ID: SYS-09

Statement: When a user’s local calendar day ends, the system shall increment the streak if counted discretionary spending did not exceed that day’s allowance, reset it otherwise, and award each 3-day, 7-day, and 30-day achievement once when first earned.

Rationale: Defined milestones provide consistent feedback on financial habits.

Test Method:

- Use a 40-day fixture: within allowance on days 1–5, over allowance on day 6, and within allowance on days 7–40.

- Run with mocked clocks for Eastern and Pacific time zones.

- Pass if all streak values match expectations, the streak resets on day 6, and achievements are first awarded on days 3, 13, and 36.

- Replay daily jobs and verify that no extra increments or achievements occur.

- Import a late transaction and verify that completed daily results remain unchanged.

Supporting Context: Daily allowance equals the remaining discretionary budget at the start of the day divided by days remaining in the period, including that day. The recorded allowance remains fixed for that day. Spending uses the latest imported data available at evaluation time without counting pending and posted versions twice. Late transactions update financial summaries and future allowances but not completed streak results. Missing financial data or a negative remaining discretionary budget resets the streak.

Tracing Information: SYS-09; proposal gamification capability.

Priority: Should Have

#### FR-14 Phone Number Verification

System Requirement ID: SYS-10

Statement: When a signed-in user submits a phone number for verification, the system shall send a six-digit code and associate the number with the account only after the correct code is entered within 10 minutes.

Rationale: Verified phone ownership reduces the risk of linking financial messages to the wrong user.

Test Method:

- Complete 10 successful verification attempts.

- Test an incorrect code, expired code, reused code, and number already linked to another account.

- Pass if successful attempts link the correct number and all failure cases leave account associations unchanged.

- Request a replacement code and verify that the earlier code no longer works.

Supporting Context: One phone number may belong to only one account. Codes expire after 10 minutes and become invalid after use or replacement.

Tracing Information: SYS-10; proposal Onboarding and Permission Manager.

Priority: Must Have

#### FR-15 Integration Revocation

System Requirement ID: SYS-10

Statement: When the system detects revoked calendar or location access or a disconnected bank connection, the system shall stop retrieving data from that source, remove its credentials or cached context, and preserve access to independent features.

Rationale: Users retain control over integrations without losing unrelated app functionality.

Test Method:

- Revoke location and calendar permissions, then foreground the app.

- Pass if cached location and events are removed and neither source supplies later guidance.

- Disconnect the only bank connection and deliver a sync webhook.

- Pass if the connection is removed through the provider, its token is deleted, and no transactions are imported.

- Verify that budgets, goals, settings, and historical records remain accessible.

- Verify that affordability requests explain the lack of current financial data and no new alerts are generated from the disconnected source.

Supporting Context: iOS changes are detected on launch or foreground. Imported transaction history and user corrections are retained after bank disconnection and labeled with the last successful sync time. Dependent features may become unavailable.

Tracing Information: SYS-10; proposal permission-management capability.

Priority: Must Have

#### FR-16 Proactive SMS Preferences

System Requirement ID: SYS-04

Statement: When a verified user disables proactive SMS alerts in the app or submits an SMS opt-out request, the system shall save the preference and prevent subsequent proactive alert submissions until the user explicitly re-enables them.

Rationale: Users must be able to control unsolicited financial notifications.

Test Method:

- Disable alerts through the app, then process a threshold-crossing transaction.

- Repeat using a provider-supported SMS opt-out.

- Pass if preferences persist and no proactive messages are submitted after opt-out.

- Re-enable through the required consent flow and verify that a later eligible alert can be submitted.

Supporting Context: Provider-level opt-out restrictions must also be honored. Re-enabling an app preference does not override a provider-level block. This requirement does not add custom reminders.

Tracing Information: SYS-04; proposal SR-4; supports SYS-10 messaging permissions.

Priority: Must Have

#### FR-17 Recommendation Eligibility and No Results

System Requirement ID: SYS-05

Statement: When evaluating recommendation candidates, the system shall exclude options that exceed the effective spending limit or conflict with explicit user filters and shall explain when no qualifying options are found.

Rationale: Recommendations must fit the user’s financial situation and stated request.

Test Method:

- Use 20 mocked candidate sets with different prices, category budgets, available-to-spend amounts, interests, and explicit request filters.

- Pass if no returned option violates the effective limit or explicit filters.

- Include empty results, missing prices, nonpositive spending limits, and unavailable financial data.

- Pass if the system explains the limitation rather than returning an unsupported recommendation.

Supporting Context: The effective limit is the lowest of the remaining category budget, available-to-spend, and any lower limit stated by the user. Interests guide ranking; explicit exclusions filter candidates. Estimated prices may qualify if labeled. An unclear category requires clarification. Missing usable prices or nonpositive limits prevent paid options from qualifying.

Tracing Information: SYS-05; proposal SR-5.

Priority: Must Have

#### FR-18 Calendar Context Updates and Guidance

System Requirement ID: SYS-07

Statement: When authorized calendar context is refreshed, the system shall reflect edited and deleted events in subsequent guidance and shall not automatically assign event costs or change available-to-spend because of calendar data alone.

Rationale: Calendar guidance should reflect current plans without treating events as confirmed expenses.

Test Method:

- Import events, edit one, delete another, and refresh.

- Ask about upcoming events.

- Pass if guidance reflects the edit and excludes the deleted event.

- Record available-to-spend before and after importing, editing, and deleting events.

- Pass if calendar changes alone do not alter the amount.

Supporting Context: The refresh trigger is defined in FR-11. Calendar events provide timing and location context. Event-cost confirmation and automatic reservations are excluded from this requirement.

Tracing Information: SYS-07; proposal Calendar and Location Context Collector.

Priority: Should Have

#### FR-19 Missing or Stale Location Handling

System Requirement ID: SYS-08

Statement: When a nearby request is received without authorized location data from the last 30 minutes, the system shall explain that nearby results are unavailable and identify how the user can enable or refresh location access.

Rationale: Old or unauthorized location data should not produce misleading nearby suggestions.

Test Method:

- Submit requests with no location, a location older than 30 minutes, and revoked location permission.

- Pass if each receives the appropriate explanation without nearby recommendations.

- Refresh authorized location and repeat.

- Pass if the request is processed under FR-12.

- Verify that non-location recommendation requests remain usable.

Supporting Context: Stale location requires refreshing through the app. Denied permission requires enabling access in device settings. Manual city/ZIP entry is not required in the initial implementation.

Tracing Information: SYS-08; proposal location-context capability.

Priority: Should Have

#### FR-20 Gamification Display

System Requirement ID: SYS-09

Statement: While a user is signed in, the app shall display the current streak, earned achievements, and the rule used to qualify for streak credit.

Rationale: Users need to understand their progress and how it was calculated.

Test Method:

- Seed users with zero streak credit, an active streak, a reset streak, and earned achievements.

- Pass if each display matches backend records and shows the qualifying rule.

- Run a daily evaluation and refresh.

- Pass if the resulting streak and achievements appear correctly.

Supporting Context: Calculation rules are defined in FR-13. Achievements persist after a streak resets. This display does not depend on the optional mini-game.

Tracing Information: SYS-09; proposal Streak and Gamification Interface.

Priority: Should Have

#### FR-21 Account Access and Sessions

System Requirement ID: SYS-10

Statement: When a user completes account registration or submits valid sign-in credentials, the system shall establish an authenticated session; when the user signs out or the session expires, the system shall require authentication before allowing further protected access.

Rationale: Financial information and account controls require authenticated access.

Test Method:

- Register and sign in with five test accounts.

- Test invalid credentials, expired sessions, and access after sign-out.

- Pass if valid accounts receive access and all invalid or inactive-session requests are denied.

- Attempt to access another user’s records and verify that the request is rejected.

Supporting Context: The team’s authentication service manages credentials and session validation. Protected features include financial records, budgets, goals, profile information, and integration controls.

Tracing Information: SYS-10; proposal Authentication and Profile Manager.

Priority: Must Have

#### FR-22 Budget Mini Game Progress

System Requirement ID: SYS-11

Statement: Where the optional budget mini-game is enabled, when a user earns a qualifying budget-streak day, the system shall add one progress point and make a corresponding progress change visible in the mini-game.

Rationale: A small game could provide an additional incentive without changing core budgeting behavior.

Test Method:

- Use five qualifying and two nonqualifying daily results.

- Pass if progress increases by exactly five points.

- Replay all events and verify that progress does not increase again.

- Verify that game progress does not modify financial records.

Supporting Context: One qualifying day earns one point. Game progress has no monetary value. Streak qualification follows FR-13. Visual presentation may be refined without changing the progress rule. This feature remains under evaluation.

Tracing Information: SYS-11; under-evaluation budget mini-game.

Priority: Could Have

#### FR-23 Budget Mini Game Persistence

System Requirement ID: SYS-11

Statement: Where the optional budget mini-game is enabled, when a user reopens the app after signing out or closing it, the system shall restore the user’s saved mini-game progress.

Rationale: Progress should persist between sessions if the mini-game is implemented.

Test Method:

- Earn progress, close the app, reopen it, and sign out and back in.

- Pass if progress matches the saved backend value after each action.

- Sign in as a second user and verify that the first user’s progress is not displayed.

- Disable the mini-game and verify that budgeting and streak features remain usable.

Supporting Context: Progress is associated with the authenticated account. The mini-game does not replace streaks or basic achievements.

Tracing Information: SYS-11; under-evaluation budget mini-game.

Priority: Could Have

#### FR-24 Recurring Expense Suggestions

System Requirement ID: SYS-12

Statement: Where recurring-expense detection is enabled, when transaction history contains at least three posted expenses with the same normalized merchant name, consecutive intervals of 25–35 days, and amounts within 10% of their median, the system shall suggest a possible monthly recurring expense.

Rationale: Repeated expenses may help users identify obligations they have not entered manually.

Test Method:

- Use fixtures with matching monthly payments, irregular intervals, differing merchants, and amounts outside the tolerance.

- Pass if all qualifying fixtures produce one suggestion and nonqualifying fixtures produce none.

- Replay synchronization and verify that an unchanged suggestion is not duplicated.

Supporting Context: Merchant normalization removes capitalization differences, extra spaces, and punctuation. Suggestions use posted transactions only and do not automatically change obligations. The suggested amount is the median of the matching payments. This initial rule is limited to monthly patterns.

Tracing Information: SYS-12; under-evaluation recurring-expense detection.

Priority: Could Have

#### FR-25 Recurring Expense Confirmation

System Requirement ID: SYS-12

Statement: Where recurring-expense detection is enabled, when a user accepts a suggestion and confirms its amount and next due date, the system shall create one obligation; when the user rejects it, the system shall leave obligations unchanged.

Rationale: Users should approve inferred commitments before they affect available spending.

Test Method:

- Accept three suggestions and reject two.

- Pass if exactly three obligations are created with the confirmed values.

- Repeat the acceptance requests and verify that no duplicates are created.

- Verify that rejected suggestions do not affect available-to-spend.

Supporting Context: Accepted suggestions use the obligation calculation rules in FR-04. An unchanged rejected suggestion is not shown again unless the user requests reconsideration. Future evidence with a materially different pattern may generate a new suggestion.

Tracing Information: SYS-12; under-evaluation recurring-expense detection.

Priority: Could Have

#### FR-26 Paycheck Schedule Management

System Requirement ID: SYS-13

Statement: Where paycheck-cycle budgeting is enabled, while a user is signed in, the system shall allow the user to enter and edit expected paycheck dates and amounts and identify the next expected payday.

Rationale: A user-entered schedule provides a manageable starting point for planning between paychecks.

Test Method:

- Enter weekly, biweekly, and irregular schedules using explicit dates.

- Edit and delete entries, then relaunch the app.

- Pass if values persist and the next payday is the earliest remaining future date.

- Submit invalid dates and negative amounts and verify that they are rejected.

Supporting Context: Expected paychecks are planning inputs, not confirmed account funds. This requirement does not automatically detect income or treat a scheduled paycheck as received.

Tracing Information: SYS-13; under-evaluation paycheck-cycle budgeting.

Priority: Could Have

#### FR-27 Paycheck Window Calculation

System Requirement ID: SYS-13

Statement: Where paycheck-cycle budgeting is enabled, when a paycheck schedule, account balance, obligation, or savings allocation changes, the system shall recalculate and display funds available until the next expected payday within 60 seconds.

Rationale: Users with changing income schedules may benefit from a shorter planning window than a calendar month.

Test Method:

- Use six independently calculated fixtures covering regular pay, irregular dates, a delayed payday, and obligations crossing a payday boundary.

- Pass if results match expected values to \$0.01 and updates complete within 60 seconds.

- Remove all future pay dates and verify that the app explains that a paycheck-window estimate is unavailable.

- Verify that normal monthly budgeting remains usable when this feature is disabled.

Supporting Context: The window starts at calculation time and ends immediately before the next expected payday. The amount equals currently available spending-account funds minus unpaid obligations and planned savings contributions due within that window, applying the no-double-counting rules in FR-04. Future expected income is not added before it is received. This is a separate planning view and does not replace the monthly available-to-spend calculation.

Tracing Information: SYS-13; under-evaluation paycheck-cycle budgeting.

Priority: Could Have

#### FR-28 Bank Connection Status and Reconnection

System Requirement ID: SYS-01

Statement: When the system detects that a linked bank connection requires renewed authorization, the app shall identify the affected connection as requiring attention, show its last successful sync time, and provide a reconnection flow. After successful reauthorization, the system shall resume synchronization and update the connection status.

Rationale: Users need to know when financial data may be outdated and how to restore access.

Test Method: Simulate a connection requiring reauthorization and a temporary provider failure. Verify that the former displays a reconnect action and the latter does not incorrectly require reauthorization. Complete and cancel mocked reconnect flows; verify that only a successful flow resumes sync, updates status and time, and preserves existing records without duplicates.

Supporting Context: Reconnection uses the provider authorization flow. A temporary failure follows NFR-02; it does not itself revoke a connection. An intentionally disconnected account follows FR-15.

Tracing Information: SYS-01; related to FR-01, FR-02, FR-15, and NFR-02. Priority: Must Have

#### FR-29 Financial History Export

System Requirement ID: SYS-06

Statement: When a signed-in user requests an export, the app shall create a downloadable CSV containing that user’s available transaction date, display name, category, and amount for a selected date range.

Rationale: Export lets users review their financial activity outside the app.

Test Method: Export seeded transactions for a selected range, including an empty range. Verify the CSV opens, contains the expected columns and only the signed-in user’s matching transactions, and reflects saved display-name and category corrections. Verify unauthenticated requests are denied.

Supporting Context: Export is a stretch goal. Access tokens, credentials, and full account numbers are excluded. The user chooses where to save the file using the platform share flow.

Tracing Information: SYS-06; related to FR-09, FR-10, and NFR-01. Priority: Could Have

#### FR-30 Calendar-Based Spending Reminders

System Requirement ID: SYS-07

Statement: For a user who has granted calendar access and enabled proactive SMS, the system shall send one SMS reminder for each upcoming event with a future start time within 24 hours, using the latest synchronized event title and start time. The reminder shall prompt the user to consider their budget without assigning an event cost.

Rationale: Event-aware reminders help users plan for possible spending while respecting their preferences.

Test Method: With a mocked clock, provider, and calendar, test upcoming and outside-window events, denied access, disabled SMS, repeat scheduler runs, and an event edited or deleted before the next refresh. Verify one reminder per eligible event, none for ineligible or deleted events, and use of updated details after refresh. Verify calendar data alone does not change available-to-spend.

Supporting Context: Eligibility uses the latest successful FR-11 refresh; edits and deletions are reflected after refresh. Reminder delivery is attempted once per event; this does not let users create or schedule arbitrary reminders. SMS preferences and failures follow FR-16 and NFR-02.

Tracing Information: SYS-07; related to FR-11, FR-16, FR-18, and SYS-17. Priority: Should Have

### 3.2 Non Functional Requirements

#### NFR-01 Financial Data Protection and User Isolation

System Requirement ID: SYS-10

Statement: The system shall encrypt stored Plaid access tokens and other sensitive financial data at rest, transmit all client and provider traffic over TLS 1.2 or higher, return no data belonging to another user, and write no access tokens, passwords, or full account numbers to application logs.

Rationale: Balance holds bank credentials and spending history. A leak, a cross-user data exposure, or a token in a log file would cause real financial and privacy harm. The proposal identifies this as the project's most significant consequence.

Test Method:

- Ownership: Run the backend privacy test suite. Every attempt to access another user's records must return 403 or 404. Deliberately removing the ownership checks must cause those tests to fail, which shows the tests are meaningful.

- Logs: Run the full test suite and one end-to-end session with sandbox accounts, then search all application and CloudWatch logs for:

<!-- -->

- the sandbox access-token prefix

- the test passwords

- full account numbers

The search must return 0 matches.

- At rest: Query the database directly. Token columns must contain no plaintext tokens.

- In transit: Scan the deployed API with a TLS scanner such as testssl.sh. It must not accept any protocol older than TLS 1.2.

Supporting Context: Encryption at rest uses RDS storage encryption plus application-level encryption of access tokens. Service credentials are stored in AWS Secrets Manager. Full account numbers are never retrieved; at most the last 4 digits are stored. This implements the proposal's Data Access and Encryption Layer.

Tracing Information: SYS-10 and SYS-01; proposal SR-1. It also addresses the "Significant consequences" row of the proposal's ABET complexity table.

Priority: Must Have

#### NFR-02 Graceful Handling of External Service Failures

System Requirement ID: SYS-01, SYS-03, SYS-05

Statement: If Plaid or the AI model and search service returns an error, provides an invalid response, or fails to respond within 20 seconds, then the system shall prevent partially applied financial updates and handle the failure as follows:

- For a user-initiated request, provide a failure response within 30 seconds of receiving the request.

- For background transaction synchronization, record a failed-sync status and make it available when the app next requests synchronization status.

- For a failed transaction synchronization, perform up to three retries after the initial attempt, within 30 minutes of the initial failure, stopping when synchronization succeeds.

Rationale: Balance depends on external services that may be unavailable or return invalid data. Failures must not produce misleading success messages or leave financial records partially updated.

Test Method:

- Setup: Use mocked providers and a mocked clock to simulate timeouts, HTTP 500 errors, and invalid responses.

- Inject 10 failures into each of four flows, for 40 cases total:

<!-- -->

- SMS affordability checks (FR-05).

- SMS budget changes (FR-06).

- Recommendation requests (FR-08).

- Transaction synchronization (FR-02).

<!-- -->

- Pass if all hold:

<!-- -->

- All 30 user-initiated cases submit an accurate failure response to the mocked SMS provider within 30 seconds.

- All 10 background synchronization cases record a failed-sync status visible in the next synchronization-status response.

- No failed operation produces a success message.

- Financial records remain unchanged by the failed operation, and the last successful sync time does not advance.

- Every failure produces an error record without exposing credentials or sensitive financial data.

<!-- -->

- Retry tests:

<!-- -->

- Keep the provider unavailable throughout the retry window. Pass if exactly three retries occur within 30 minutes and automatic retries then stop.

- Restore the provider before the second retry. Pass if synchronization succeeds on that retry, applies each update once, and cancels the remaining retry.

<!-- -->

- SMS failure test: Make the SMS provider reject the failure response. Pass if the system records the delivery failure and makes the request’s failure status available in the app.

Supporting Context:

- The timeout applies to each external-service attempt. Invalid responses include malformed data or missing fields required to complete the operation.

- Financial updates from one operation are committed together or rolled back together. Error logs, retry counters, and failure-status records may still be saved.

- The retry policy applies to transaction synchronization. SMS budget changes are not automatically replayed.

- Response timing ends when the SMS provider accepts the message, not when the mobile carrier delivers it.

- Previously completed financial updates remain intact. A failed synchronization does not erase earlier successful data.

Tracing Information: SYS-01, SYS-03, SYS-05; proposal SR-1, SR-3, SR-5; supports the proposal’s external-service fallback behavior.

Priority: Must Have

#### NFR-03 Dashboard Load Performance

System Requirement ID: SYS-06

Statement: When a signed-in user opens the dashboard, the iOS app shall display all dashboard content within 3 seconds for at least 95% of loads.

Rationale: If the dashboard feels slow, users stop checking it and lose sight of the data behind Balance's guidance.

Test Method:

- Setup:

<!-- -->

- A physical test iPhone. Proposed: an iPhone 13 on the current iOS release.

- A Wi-Fi connection to the staging backend on Elastic Beanstalk.

- A seeded test user with 3 accounts, 500 transactions (about 6 months), 10 budgets, and 2 goals.

<!-- -->

- Procedure: Perform 50 dashboard loads, a mix of cold app launches and returns to the screen. Measure each from when the screen is opened until all values are rendered, using XCTest performance metrics.

- Pass if: the 95th-percentile load time is 3.0 s or less, and no single load exceeds 6 s.

Supporting Context: A load is complete when every element listed in FR-09 shows current data and no loading indicator remains. The test device and data size were open questions in the brainstorm, so the values above are proposals for the team to confirm.

Tracing Information: SYS-06; proposal SR-6.

Priority: Should Have

#### NFR-04 iOS Accessibility

System Requirement ID: SYS-06, SYS-10

Statement: The iOS app shall provide VoiceOver labels for every interactive element on the onboarding, dashboard, budget editor, and settings screens, and shall show no truncated or overlapping text or controls at any Dynamic Type size up to AX3.

Rationale: Users with low vision or who rely on a screen reader must be able to manage their money in the app. Large text sizes are also where layouts most often break, which the brainstorm specifically called out.

Test Method:

- Automated audit: Run XCTest's accessibility audit and Xcode's Accessibility Inspector on all 4 screens. Pass if there are 0 missing-label or contrast issues.

- VoiceOver walkthrough: A team member completes 5 core tasks using VoiceOver with Screen Curtain on (so the screen is dark):

<!-- -->

- link an account

- find a budget's remaining amount

- edit a budget

- recategorize a transaction

- revoke a permission Pass if all 5 tasks can be completed.

<!-- -->

- Text Sizes: Capture screenshots of each screen at the default size, at xxxLarge, and at AX3. Pass if there are 0 instances of truncated or overlapping text or controls.

Supporting Context: Dynamic Type is iOS's system-wide text-size setting, and AX1 to AX5 are its larger accessibility sizes. AX3 is a proposed upper bound. This requirement can be tied to WCAG 2.2 AA in the Standards section.

Tracing Information: SYS-06 and SYS-10; proposal SR-6. The onboarding coverage is a new capability from the proposal's Onboarding and Permission Manager.

Priority: Must Have

#### NFR-05 Testable External Integrations

System Requirement ID: \[SYS-01, SYS-03, SYS-05

Statement: The system shall allow the complete backend test suite, including the Plaid, SMS, and AI service integration tests, to run against simulated provider responses with no live provider credentials and finish within 10 minutes.

Rationale: The team can debug and verify the integrations without live bank accounts, real texts, or AI usage costs on every run. This comes from the brainstorm item to make integrations testable with fake provider responses.

Test Method:

- Setup: Run pytest in GitHub Actions using the team's Docker Postgres setup. Leave all provider credentials unset and block outbound network access except to the database.

- Pass if all hold:

<!-- -->

- 100% of tests pass.

- Every provider adapter has at least one success, one error, and one timeout test, which also supports NFR-02.

- pytest-cov reports at least 80% line coverage for the adapter modules.

- The full suite finishes in under 10 minutes.

Supporting Context: Adapters are the proposal's Plaid Integration Adapter, SMS Webhook Handler, and AI Model and Search Client. Each is wrapped behind an interface so tests can substitute simulated responses. This builds on the existing 40-test suite, which already runs on both SQLite and Postgres. The 80% coverage target is a proposal for the team to confirm.

Tracing Information: SYS-01, SYS-03, SYS-05; proposal SR-1, SR-3, SR-5.

Priority: Should Have

## 4 Deliverables

| **ID** | **Tangible output**                            | **Contents and completion evidence**                                                                                                                                                                                                                                                                                                                                                 | **Requirement IDs**                                                            |
|--------|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| DEL-01 | Native iOS Application Build                   | An installable iOS application containing onboarding, account management, financial dashboards, budget and goal management, transaction corrections, permission controls, and financial streaks. Completion will be demonstrated through a working application build, screenshots, and successful functional and accessibility tests.                                                | FR-03 FR-09 FR-10 FR-13 FR-14 FR-15 FR-16 FR-20 FR-21 NFR-03 NFR-04; FR-28     |
| DEL-02 | Deployable Backend and Financial Database      | A deployable FastAPI backend and PostgreSQL database containing the financial account integration, transaction synchronization, budget calculation, and user data management services. Completion will be demonstrated through a working deployment, documented API endpoints, Plaid Sandbox integration tests, and successful financial calculation and security tests.             | FR-01 FR-02 FR-03 FR-04 FR-10 FR-15 FR-21 NFR-01 NFR-02 NFR-05; FR-28          |
| DEL-03 | SMS Agent and Messaging Service                | A deployable SMS messaging service integrated with the conversational agent, supporting affordability questions, confirmed budget changes, and proactive spending alerts. Completion will be demonstrated through recorded test conversations, confirmation-flow tests, and verification of messaging preferences and failure handling.                                              | FR-05 FR-06 FR-07 FR-16 NFR-01 NFR-02 NFR-05; FR-30                            |
| DEL-04 | Recommendation and Context Integration Service | A deployable recommendation component integrating external search with financial constraints, user preferences, calendar information, and location context. Completion will be demonstrated through example recommendations with pricing and source links, calendar and location test scenarios, and recommendation eligibility tests.                                               | FR-08 FR-11 FR-12 FR-17 FR-18 FR-19 NFR-02 NFR-05                              |
| DEL-05 | Background Processing and Scheduling Service   | A deployable background worker and scheduler supporting transaction updates, financial recalculations, budget threshold alerts, and daily streak and achievement processing. Completion will be demonstrated through execution logs, automated scheduling tests, and verification that repeated events do not produce duplicate transactions, alerts, or streak rewards.             | FR-02 FR-04 FR-07 FR-13 FR-20 NFR-02 NFR-05; FR-30                             |
| DEL-06 | Verification and Documentation Package         | A project repository containing automated test suites, CI test reports, security and accessibility test results, API documentation, architecture diagrams, deployment instructions, and a requirements traceability matrix. Completion will be demonstrated through reproducible test runs, documented verification results, and instructions for building and deploying the system. | FR-01 through FR- 21 NFR-01 through NFR-05; FR-28, FR-30; FR-29 if implemented |
| DEL-07 | Optional Feature Extension Package             | If approved, optional components for the budget mini-game, recurring expense detection, paycheck cycle budgeting, or financial history export, with integration and test evidence. Unimplemented features are documented as deferred.                                                                                                                                                | FR-22 through FR-27; FR-29 (conditional)                                       |

## 5 Standards

### 5.1 ISO/IEC 27001:2022 — Information Security Management Systems (2022)

Standard: International Organization for Standardization (ISO) and International Electrotechnical Commission (IEC), ISO/IEC 27001:2022, Information Security Management Systems — Requirements \[1\].

URL: <https://www.iso.org/standard/27001>

Applicability: Balance connects to users' bank accounts through Plaid and handles sensitive financial information, including account balances, transactions, and access tokens. ISO/IEC 27001:2022 provides a framework for managing information security risks and protecting sensitive data.

Design and Code Impact: We will apply relevant security principles by encrypting Plaid access tokens and sensitive financial data, using TLS 1.2 or higher for data transmission, and restricting users from accessing other users' information.

Compliance Plan: We will follow the tests in NFR-01 to verify encryption, check that application logs do not expose credentials, and confirm that users cannot access another user's financial records. We will also use a TLS scanner to verify that connections do not accept protocols older than TLS 1.2.

Related Requirements: FR-01, FR-15, FR-21, NFR-01.

### 5.2 NIST SP 800-63B-4 — Digital Identity Guidelines: Authentication and Authenticator Management (2025)

Standard: National Institute of Standards and Technology (NIST), NIST SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management \[2\].

URL: <https://doi.org/10.6028/NIST.SP.800-63B-4>

Applicability: Balance requires users to register, sign in, sign out, and verify their phone numbers before accessing financial information through SMS. NIST SP 800-63B-4 provides guidelines for secure user authentication and credential management.

Design and Code Impact: We will use the applicable guidelines to manage authenticated sessions, restrict access to protected financial information, and support secure account authentication.

Compliance Plan: We will follow FR-21 to test valid and invalid login attempts, expired sessions, and access after sign-out. We will also test the phone number verification process in FR-14, including incorrect, expired, and reused verification codes, and review the authentication implementation against applicable NIST guidance.

Related Requirements: FR-14, FR-21, NFR-01.

### 5.3 WCAG 2.2 — Web Content Accessibility Guidelines (2023)

Standard: World Wide Web Consortium (W3C), Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation \[3\].

URL: <https://www.w3.org/TR/WCAG22/>

Applicability: Balance includes an iOS application where users view financial summaries, manage budgets, and update account settings. WCAG 2.2 provides accessibility criteria that can guide the design of an interface usable by people with different visual and physical abilities.

Design and Code Impact: We will apply relevant accessibility principles by providing VoiceOver labels for interactive elements and supporting Dynamic Type text sizes up to AX3 without overlapping or truncated controls.

Compliance Plan: We will follow NFR-04 by using XCTest accessibility audits and Xcode Accessibility Inspector to check for missing labels and contrast issues. We will also test five core tasks using VoiceOver and verify that the main screens display correctly at different text sizes.

Related Requirements: FR-09, FR-10, FR-21, NFR-04.

## 6 Development Methodology

Chosen methodology: Scrum, with two-week sprints

The team chose Scrum because Balance is new product development with a fixed end date and four subsystems that have to come together: the backend API, the Plaid integration, the SMS agent and the iOS app. Two-week sprints make us integrate these pieces regularly, so problems such as failed Plaid webhooks show up early instead of at the end of the semester. Each sprint also ends with a working demo for our mentor and course staff. Sprint reviews and retrospectives suit the parts of Balance with no obvious solution, such as the affordability logic and the agent's prompts, which we can refine each sprint against test scenarios and user feedback. We considered Kanban, but its continuous flow lacks the fixed cadence and milestones we need to meet Senior Design deadlines. Because we are a part-time student team, we will plan each sprint around members' available hours and leave breaks and exam weeks unscheduled.

## 7 Verification and Validation Plan

Verification and validation plan: [Balance Verification and Validation Plan (PDF)](https://github.com/balance-budgeting-team/balance-budgeting/blob/main/doc/Balance_Verification_and_Validation.pdf)

## 8 Project Schedule

Final Gantt chart: [Balance Spring 2027 Gantt Chart (PDF)](https://github.com/balance-budgeting-team/balance-budgeting/blob/main/doc/Balance_Gantt_Spring2027.pdf)

The chart covers all 16 weeks of SD II (Jan 11 to May 1, 2027) as eight two-week Scrum sprints (Sprint 0 to Sprint 7). It builds on our Exercise 6 drafts and the schedule in the Verification and Validation Plan, and breaks the work into 63 tasks across 11 workstreams, each with an owner.

### 8.1 Milestones and Integration Checkpoints

| ID | Date | Checkpoint |
| --- | --- | --- |
| M0 | Jan 22, 2027 | CI pipeline and AWS staging environment live |
| M1 | Feb 19, 2027 | Walking skeleton: Plaid to database to SMS round trip (IT-1), V1 SMS check |
| M2 | Mar 5, 2027 | MVP demo, system test ST-1 (FR-01 to FR-06), V2 acceptance, stretch go/no-go |
| IT-2 | Mar 26, 2027 | Feature integration: alerts, agent tools, editors (FR-07, FR-10, FR-16) |
| M3 | Apr 9, 2027 | Beta: system test ST-2 (all committed FRs), V3 usability with 8 users |
| M4 | Apr 23, 2027 | Release candidate and code freeze |
| M5 | Quiet Week (Apr 26 to May 1, 2027) | Final presentation and live demo of the deployed system |

### 8.2 Workstreams and Owners

| Workstream | Main owner(s) |
| --- | --- |
| 1 Setup and infrastructure | Whole team |
| 2 Authentication and security (SYS-10) | Aishwarya Aswin, Srikar Mallajosyula |
| 3 Plaid bank integration (SYS-01) | Jackson Graff |
| 4 Budget and goal engine (SYS-02) | Aishwarya Aswin |
| 5 SMS agent (SYS-03) | Srikar Mallajosyula |
| 6 Proactive alerts (SYS-04) | Hitaesh Saravanarajan |
| 7 iOS app (SYS-06) | Jackson Graff |
| 8 Recommendations and context (SYS-05, SYS-07, SYS-08) | Hitaesh Saravanarajan |
| 9 Streaks and gamification (SYS-09) | Aishwarya Aswin |
| 10 Testing, integration, and V&V | Whole team |
| 11 Deployment and final demo | Whole team |

### 8.3 How the Schedule Meets the Requirements

- **Holidays and breaks:** MLK Day (Jan 18) and Spring Break (Mar 15 to 20) have no work scheduled. No project work is planned during finals week (May 3 to 8).
- **Testing throughout:** unit tests and automated regression run on every pull request from Sprint 0. Validation checkpoints V0 to V4 and test cycles IT-1, ST-1, IT-2, ST-2, and ST-3 are spread across the semester, with fix windows after each one.
- **Integration checkpoints:** IT-1 (Feb 19), ST-1 (Mar 5), IT-2 (Mar 26), ST-2 (Apr 9), and ST-3 on the release candidate.
- **Realistic workload:** each sprint keeps about 15% of capacity for bug fixes and course deliverables, and tasks are split so no one has a single small task for a whole week. After the Apr 23 code freeze, only S1 fixes are merged, and each one triggers a full regression run.
- **Final demo:** the deployed system is demonstrated live during Quiet Week.

Test IDs and validation checkpoints match the Verification and Validation Plan and the RVTM.

## 9 GenAI Statement

LLMs like ChatGPT and Claude were used to help organize and formalize our thoughts in an effective manner in this document. All ideas presented are originally ours, with gen ai helping with the writing of this document. Claude (Anthropic) was also used to merge the team's Exercise 6 drafts into the final Gantt chart and to draft the Section 8 summary; the team set the tasks, owners, and dates.

## 10 References

\[1\] International Organization for Standardization and International Electrotechnical Commission, Information security, cybersecurity and privacy protection — Information security management systems — Requirements, ISO/IEC 27001:2022, Oct. 2022. \[Online\]. Available: <https://www.iso.org/standard/27001>. \[Accessed: Oct. 15, 2026\].

\[2\] D. Temoshok et al., Digital Identity Guidelines: Authentication and Authenticator Management, NIST Special Publication 800-63B-4, National Institute of Standards and Technology, Jul. 2025. \[Online\]. Available: <https://doi.org/10.6028/NIST.SP.800-63B-4>. \[Accessed: Oct. 15, 2026\].

\[3\] World Wide Web Consortium, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation, Oct. 2023. \[Online\]. Available: <https://www.w3.org/TR/WCAG22/>. \[Accessed: Oct. 15, 2026\].
