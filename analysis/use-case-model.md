# Use Case Model

TITLE: Development of a Web-based Student Housing Vacancy Map using Next.js for Visayas State University - Main Campus Students
TEAM: TRAJECT

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate users
    a. Sign up
    b. Sign in
    c. Sign out
    l. Show authentication error
B. Manage accounts and roles
C. Access clients
D. Discover vacancies
    d. Filter vacancies
E. Submit vacancy sighting
F. Protect vacancy locations
G. Manage vacancy lifecycle
H. Confirm or flag vacancy
I. Report problematic vacancy information
J. Use subscriptions and sponsorships
    j. Purchase subscription access
    k. View sponsorship placements

## Actors
1. System Administrator
2. Administrator
3. Moderator
4. Contributor
5. Guest
6. Payment Gateway

## Generalizations

## Communications
1 -> A
2 -> A
3 -> A
4 -> A
5 -> A
B <- {1, 2}
1 -> C
2 -> C
3 -> C
4 -> C
5 -> C
1 -> D
2 -> D
3 -> D
4 -> D
5 -> D
1 -> E
2 -> E
3 -> E
4 -> E
1 -> F
2 -> F
3 -> F
4 -> F
5 -> F
1 -> G
2 -> G
3 -> G
4 -> G
5 -> G
1 -> H
2 -> H
3 -> H
4 -> H
1 -> I
2 -> I
3 -> I
4 -> J
5 -> J
J <- 6

## Relationships
A -> {a, b, c}
l <- A
D -> d
J -> {j, k}

## Specifications
A:
- pre-condition: The user has access to a client.
- post-condition: The user's account session reflects the selected authentication action.
- exception: If the account details are invalid, then show an authentication error on the authentication view.
B:
- pre-condition: The administrator is signed in with account-management permission.
- post-condition: The selected account or role reflects the administrator's change.
- exception: If the administrator lacks account-management permission, then show an authorization error on the account-management view.
C:
- pre-condition: The user has an available Web or Android client.
- post-condition: The selected client opens the Kodiak MVP.
- exception: If the selected client cannot open the MVP, then show an access error on the client.
D:
- pre-condition: The user has opened the vacancy map.
- post-condition: The map shows the community-reported vacancies available to the user.
- exception: If no vacancy data can be loaded, then show a loading error on the map.
E:
- pre-condition: The contributor is signed in and has the required vacancy observation details.
- post-condition: The vacancy sighting is stored with an approximate location and its submitted details.
- exception: If required sighting details are missing, then show a validation error on the submission view.
F:
- pre-condition: A vacancy sighting has a location that can be protected.
- post-condition: Other users can see only the protected approximate location.
- exception: If the location cannot be protected, then reject the sighting and show a privacy error on the submission view.
G:
- pre-condition: A vacancy report exists with configured lifecycle settings.
- post-condition: The report's active state follows the configured active period, confirmation reset period, and creation hard cap.
- exception: If the lifecycle settings are unavailable, then show a configuration error on the report-management view.
H:
- pre-condition: The contributor is signed in and a vacancy report is available for feedback.
- post-condition: The report records the user's confirmation or no-longer-available flag without a visible reputation score.
- exception: If the report cannot accept feedback, then show a feedback error on the vacancy view.
I:
- pre-condition: The user can identify problematic vacancy information.
- post-condition: The issue is placed in the moderation queue with its selected report reason.
- exception: If the issue report is incomplete, then show a validation error on the report view.
J:
- pre-condition: The user has opened the subscription or sponsorship area.
- post-condition: The user can access the selected subscription or sponsorship interaction.
- exception: If the payment gateway rejects a subscription transaction, then show a payment error on the subscription view.

## Basic flow
A:
1. The user opens the authentication view. -> The system shows sign-up, sign-in, and sign-out actions.
2. The user selects an authentication action. -> The system shows the corresponding account form or ends the session.
3. The user submits valid account information. -> The system updates the account session and opens the client.
B:
1. The administrator opens account management. -> The system shows accounts and their assigned roles.
2. The administrator changes an account or role. -> The system validates the administrator's permission.
3. The administrator confirms the change. -> The system stores the account-management change.
C:
1. The user selects a client. -> The system opens the Kodiak MVP in the selected client.
D:
1. The user opens the vacancy map. -> The system loads community-reported vacancies.
2. The user selects vacancy filters. -> The system shows matching Bedspace, Solo Room, or Shared Room reports.
E:
1. The contributor opens vacancy submission. -> The system shows the vacancy sighting fields.
2. The contributor enters the approximate location and observation details. -> The system validates the submitted sighting.
3. The contributor submits the sighting. -> The system stores the vacancy report for discovery.
F:
1. The system receives a vacancy location. -> The system protects the location before displaying the report.
2. The user opens the vacancy report. -> The system shows only the approximate, fuzzed location.
G:
1. The system reads the configured lifecycle settings. -> The system determines the report's active period and creation hard cap.
2. The system receives a confirmation. -> The system resets the report's active period according to the configured setting.
3. The system reaches an expiration condition. -> The system marks the report inactive.
H:
1. The contributor opens an active vacancy report. -> The system shows confirmation and no-longer-available actions.
2. The contributor selects an action. -> The system records the feedback without showing a reputation score.
I:
1. The user opens the report action. -> The system shows the available problematic-information reasons.
2. The user selects a reason and submits the report. -> The system places the report in the moderation queue.
J:
1. The user opens the subscription or sponsorship area. -> The system shows subscription access and identified sponsorship placements.
2. The user selects subscription access. -> The system sends the transaction request to the payment gateway.
3. The payment gateway accepts the transaction. -> The system records the subscription access.
```
