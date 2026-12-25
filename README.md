# ModGuard – Salesforce Content Moderation & Trust Safety Console

**A Salesforce-powered platform for intelligent content moderation, case management, and community safety.**

ModGuard is a content moderation and trust & safety management solution built on the Salesforce platform. It helps moderation teams identify potentially harmful community content, manage user reports, review moderation cases, and take appropriate actions through a centralized Moderator Console.

The platform combines Salesforce Apex, Lightning Web Components (LWC), custom objects, triggers, permission sets, and automation to create a structured moderation workflow with role-based access control.

---

## Project Overview

Online communities generate large amounts of user content, making it difficult to identify inappropriate posts and manage reports efficiently.

ModGuard addresses this challenge by providing a centralized moderation environment where moderators can:

- Identify flagged community posts.
- Review reported content and associated moderation cases.
- Apply moderation decisions such as Approve, Escalate, Remove, and Warn User.
- Track user warnings and moderation history.
- Manage blocked keywords and moderation rules.
- Enforce permission-based access to sensitive moderation operations.

## Key Features

### 1. Moderator Console
A centralized Lightning Web Component interface featuring:

- Dashboard with moderation KPI cards.
- Flagged Posts & Review section.
- Moderation Cases management.
- Blocked Keywords management.
- User Warnings.
- Moderation History.

### 2. Content Moderation
- Automatically checks community posts against configured blocked keywords.
- Identifies and flags potentially inappropriate content.
- Tracks content reports and their statuses.
- Displays relevant post and case information for moderators.

### 3. Moderation Actions

| Action | Functionality |
|---|---|
| Approve | Approves a post and resolves its moderation case. |
| Escalate | Escalates a case and increases its priority. |
| Remove | Removes violating content and resolves related reports. |
| Warn User | Issues a warning and updates the user's risk score. |

### 4. User Warning and Risk Management
- Creates warning records for moderation decisions.
- Maintains user warning history.
- Increases risk score when warnings are issued.
- Supports warning levels: First Notice, Formal Warning, and Final Warning.
- Suspends an account after the configured warning threshold is reached.

### 5. Security and Access Control
- Custom permissions for moderation activities.
- Permission sets for Junior Moderator, Senior Moderator, and Trust & Safety roles.
- Apex sharing and user-mode data access controls.
- Server-side authorization for restricted moderation actions.
- Field-level and object-level security considerations.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Salesforce Platform | Application platform and data management |
| Apex | Backend business logic and moderation processing |
| Lightning Web Components | Interactive Moderator Console |
| JavaScript | Component logic and event handling |
| HTML & CSS | Console interface and styling |
| SOQL | Salesforce data retrieval |
| Salesforce Flows | Automation workflows |
| Permission Sets | Role-based access control |
| Salesforce Developer Edition | Development and deployment environment |
| VS Code / Salesforce Web Console | Development and source management |

## System Architecture

```text
             MODGUARD PLATFORM
                     |
          Salesforce Lightning UI
                     |
           Moderator Console (LWC)
                     |
          ModGuardConsoleController
                     |
          Apex Business Logic Layer
                     |
       +-------------+-------------+
       |             |             |
   Post Handler   Report Handler  Case Handler
       |             |             |
       +-------------+-------------+
                     |
             Salesforce Database
                     |
       +-------------+-------------+
       |             |             |
  Community      Moderation     User Warning
    Posts           Cases          Records
       |
  Content Reports
       |
  Blocked Keywords
```

## Salesforce Data Model

The project uses custom Salesforce objects to manage moderation information.

| Custom Object | Purpose |
|---|---|
| `Platform_User__c` | Stores community user information and account status. |
| `community_post__c` | Stores community posts and their moderation status. |
| `content_report__c` | Stores reports submitted against community posts. |
| `blocked_keyword__c` | Maintains blocked keywords and matching rules. |
| `Moderation_Case__c` | Manages moderation cases and decisions. |
| `User_Warning__c` | Maintains warning records issued to users. |

## Moderator Workflow

1. A community post is submitted.
2. The system checks the post against configured blocked keywords.
3. Potentially inappropriate content is flagged for review.
4. Moderators review the post and related reports.
5. An authorized moderator selects an appropriate moderation action.
6. Apex processes the decision and updates the related Salesforce records.
7. User warnings and risk scores are updated when applicable.
8. Moderation information is displayed in the console.

## Project Structure

```text
ModGuard/
│
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/
│           │   ├── ModGuardConsoleController.cls
│           │   ├── CommunityPostTriggerHandler.cls
│           │   ├── ContentReportTriggerHandler.cls
│           │   ├── ModerationCaseTriggerHandler.cls
│           │   └── ModGuardKeywordChecker.cls
│           │
│           ├── triggers/
│           │   ├── CommunityPostTrigger.trigger
│           │   ├── ContentReportTrigger.trigger
│           │   └── ModerationCaseTrigger.trigger
│           │
│           └── lwc/
│               ├── modGuardModeratorConsole/
│               ├── modGuardFlaggedPosts/
│               ├── modGuardPostDetails/
│               ├── modGuardCaseDetails/
│               └── modGuardDecisionPanel/
│
├── README.md
└── sfdx-project.json
```

*The structure above highlights the main project components; additional metadata and test files may also be present.*

## Security Model

ModGuard uses custom permissions to control moderation operations.

| Permission | Authorized Actions |
|---|---|
| `ModGuard_can_Moderate_Cases` | Approve and Escalate |
| `ModGuard_Can_Remove_And_Warn` | Remove and Warn User |

The intended permission hierarchy separates routine moderation activities from more sensitive actions.

- **Junior Moderator:** Approve and Escalate.
- **Senior Moderator:** Approve, Escalate, Remove, and Warn User.
- **Trust & Safety:** Broader moderation and administrative responsibilities, subject to assigned permissions.

All sensitive actions must be validated on the server side rather than relying only on UI button visibility.

## Testing and Verification

The project includes Apex test classes and functional verification of moderation workflows.

Testing areas include:

- Apex trigger execution.
- Moderation case assignment.
- Duplicate warning prevention.
- Warning record creation.
- Moderation action processing.
- Post and report status updates.
- Permission-based action restrictions.
- Security and record-access verification.

**Note:** Actual test results and coverage should be recorded from the final Salesforce test run.

## Getting Started

### Prerequisites

- Salesforce Developer Edition account.
- Visual Studio Code.
- Salesforce Extension Pack.
- Salesforce CLI.
- Access to the ModGuard Salesforce organization.

### Setup

1. Clone the repository:

   ```bash
   git clone <YOUR_GITHUB_REPOSITORY_URL>
   ```

2. Open the project in Visual Studio Code.

3. Install the Salesforce Extension Pack.

4. Authorize your Salesforce organization:

   ```bash
   sf org login web
   ```

5. Deploy the project metadata:

   ```bash
   sf project deploy start
   ```

6. Open your Salesforce organization and launch the ModGuard Console application.

*Ensure the required custom objects, fields, picklist values, permission sets, and other metadata are deployed before using the application.*

## Project Objectives

- Build a centralized Salesforce moderation platform.
- Automate the identification of potentially inappropriate content.
- Simplify moderation case management.
- Implement secure, permission-based moderation actions.
- Maintain user warning and moderation records.
- Improve visibility into community safety operations.

## Future Enhancements

- AI-powered content classification.
- Advanced spam and abuse detection.
- Real-time moderation notifications.
- Detailed analytics and reporting dashboards.
- Dedicated moderator queues and workload distribution.
- Comprehensive audit logging for every moderation decision.

## Conclusion

ModGuard demonstrates how the Salesforce ecosystem can be used to develop a structured content moderation and trust & safety platform.

By combining Lightning Web Components, Apex automation, custom data models, and permission-based security, the project provides a centralized approach to managing community content, moderation decisions, and user safety.

---

**Project:** ModGuard  
**Platform:** Salesforce  
**Domain:** Content Moderation & Trust & Safety  
**Development:** Salesforce Apex, Lightning Web Components, SOQL and Salesforce Automation

