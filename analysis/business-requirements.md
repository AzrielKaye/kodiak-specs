# Business Requirements

TITLE: Development of a Web-based Student Housing Vacancy Map using Next.js for Visayas State University - Main Campus Students
TEAM: TRAJECT

## Requirements

```markdown
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely.
2. Administrators can manage user accounts and assign their roles.
3. The users can access the MVP through Web and Android clients.
4. The users can discover community-reported vacancies on a map and filter them by Bedspace, Solo Room, and Shared Room.
5. Contributors can submit a vacancy sighting with an approximate location, housing type, gender restriction if stated, optional short description, and observation time.
6. The app will show only approximate, fuzzed locations to other users, will never show exact vacancy coordinates, will avoid per-user trails, will apply aggregation thresholds where information is shared in aggregate, and will obtain consent before any data resale.
7. The app will expire reports after the configured active period, reset that period after confirmation, and enforce the configured creation hard cap.
8. Contributors can confirm availability or flag that a vacancy is no longer available without receiving visible reputation scores.
9. Users can report spam, wrong location, misleading information, or no longer available vacancies for moderation.
10. The app will support optional paid subscription access while preserving free core discovery and will display clearly identified sponsorship placements.
---
-1. The website and Android client will maintain a consistent look and feel throughout.
-2. The app will provide online help for navigation and contribution tasks.
-3. The app will provide detailed performance targets, localization, and accessibility behavior.
-4. The app will provide landlord accounts and landlord-managed listings.
-5. The app will provide booking, rental applications, payments, deposits, contracts, reservations, or rent collection.
-6. The app will provide direct messaging and property-management workflows.
-7. The app will provide credits, money, or convertible rewards for contributors.
-8. The app will resell data or provide aggregate analytics beyond the MVP privacy controls.

## Functional Requirements
1. User Authentication: The system shall allow the users to sign up, sign in, and sign out with their own accounts.
2. User Management: The system shall allow the users to manage accounts and assign the System Administrator, Administrator, Moderator, Contributor, and Guest roles according to administrative permissions.
3. Platform Access: The system shall allow the users to access the MVP through the Web and Android clients.
4. Vacancy Discovery: The system shall allow the users to view community-reported vacancies on a map and filter them by Bedspace, Solo Room, and Shared Room.
5. Vacancy Submission: The system shall allow the users to submit a vacancy sighting with an approximate location, housing type, stated gender restriction when available, an optional short description, and observation time.
6. Location Privacy: The system shall allow the users to view only approximate, fuzzed locations, shall prevent exact vacancy coordinates from being shown to other users, shall avoid per-user trails, shall apply aggregation thresholds where information is shared in aggregate, and shall obtain consent before any data resale.
7. Vacancy Lifecycle: The system shall allow the users to use configurable active-period, confirmation-reset, and creation-hard-cap settings, with MVP values of 14 days, 14 days, and 30 days.
8. Community Feedback: The system shall allow the users to confirm availability or flag a vacancy as no longer available without displaying reputation scores.
9. Moderation Queue: The system shall allow the users to submit reports for spam, wrong location, misleading information, or no longer available vacancies to a moderation queue.
10. Subscription Access: The system shall allow the users to purchase optional subscription access to the service while keeping core vacancy discovery available without that subscription.
10. Sponsorship Placements: The system shall allow the users to view clearly identified sponsorship placements from relevant local housing sponsors.
```
