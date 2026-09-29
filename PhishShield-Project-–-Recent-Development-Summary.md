# PhishShield Project – Recent Development Summary

## 1. Project Overview

**PhishShield** is a phishing awareness and simulation platform designed to help organizations improve their users' ability to identify phishing emails.

The platform consists of multiple backend microservices that communicate through events and expose functionality through an API Gateway. The frontend consumes these APIs to provide functionality such as phishing simulations, reporting, education, XP tracking, analytics, and communication visualization.

The recent development work has focused primarily on:

- API standardization between the backend and frontend.
- Analytics and dashboard functionality.
- Communication tracking and graph visualization.
- Authentication and authorization.
- Integration between backend microservices.

---

# 2. API Service Contract

A formal **PhishShield API Service Contract** was established to define the interface between the backend and frontend teams.

The contract is versioned and currently defined as:

```text
Version: 1.0.0
Status: Agreed
Date: 2026-09-01
```

The contract defines:

- Authentication requirements.
- Authorization and roles.
- API environments.
- Endpoint definitions.
- Request and response structures.
- Error handling.
- OpenAPI specification.

All changes to the API contract should be discussed and approved by both teams, and breaking changes require a version bump.

## 2.1 Environments

### Staging

```text
https://capstone-five-guys.dns.net.za/staging
```

### Local Development

```text
http://localhost:3001
```

---

# 3. Authentication & Authorization

Protected endpoints require a valid JWT issued by Auth0.

The token is supplied using the `Authorization` header:

```http
Authorization: Bearer <JWT>
```

The platform uses the following roles:

```text
admin
analyst
user
```

Roles are stored in the Auth0 custom claim:

```text
https://phishshield/roles
```

Public endpoints explicitly disable security using:

```yaml
security: []
```

The API also defines standard responses for:

- `401 Unauthorized`
- `403 Forbidden`
- `500 Internal Server Error`

---

# 4. Standard Error Format

API errors follow a common structure:

```json
{
  "statusCode": 400,
  "message": "Human readable error message",
  "error": "Bad Request"
}
```

This gives the frontend a consistent structure for handling API errors.

---

# 5. Main API Areas

The API contract currently groups functionality into several areas.

| Area | Purpose |
|---|---|
| **Accounts** | Registration, authentication, and user profiles |
| **Emails** | Phishing email template management |
| **Batch Emails** | Bulk phishing email sending |
| **Reports** | User-submitted phishing reports |
| **XP** | Experience point tracking |
| **Education** | Security awareness training |
| **Analytics** | Statistics for the administration dashboard |
| **Webhook** | Receiving Resend email events |

---

# 6. Accounts API

The Accounts API handles user authentication and profile information.

## 6.1 Registration

```http
POST /api/accounts/auth/register
```

The registration request supports:

- Email.
- Password.
- Name.
- Department.

Departments currently include:

```text
IT & Security
Finance
Human Resources
Legal & Compliance
Operations
Executive
```

## 6.2 Login

```http
POST /api/accounts/auth/login
```

The login request accepts:

- Email.
- Password.
- Optional OTP request.

The response can contain:

```json
{
  "access_token": "...",
  "expires_in": 3600,
  "requiresOTP": false
}
```

## 6.3 Current User

```http
GET /api/accounts/auth/me
```

Returns the profile of the currently authenticated user.

## 6.4 User List

```http
GET /api/accounts/users
```

Provides a list of users for authorized administrative or analyst users.

---

# 7. Analytics Service

The Analytics Service provides aggregated information for the PhishShield Analytics Dashboard.

The service does not need to be called directly to record individual events.

Instead, it listens to events published by other services through RabbitMQ and builds a local event store.

## 7.1 Event Sources

### Mailing Service

Publishes:

```text
mailing.send
mailing.batch_send
```

These events allow Analytics to track emails sent.

### Report Service

Publishes:

```text
report.submitted
```

These events allow Analytics to track submitted phishing reports.

### XP Service

Publishes:

```text
xp.give
```

These events allow Analytics to track XP awarded and infer confirmed phishing reports.

### Education Service

Publishes:

```text
education.assign
education.completed
```

These events allow Analytics to track:

- False-positive reports.
- Education assignments.
- Education completions.

---

# 8. Analytics Phase 1

The initial Analytics implementation provided endpoints for:

- KPI totals.
- Report statistics.
- Mailing statistics.
- Time-series data.
- XP leaderboard.
- Per-user statistics.

## 8.1 Overview

```http
GET /api/analytics/overview
```

Returns overall KPI totals such as:

```json
{
  "totalEmailsSent": 120,
  "totalReports": 45,
  "confirmedPhishing": 18,
  "falsePositives": 27,
  "totalXpGiven": 350,
  "educationAssigned": 27,
  "educationCompleted": 15
}
```

## 8.2 Reports

```http
GET /api/analytics/reports?from=2026-01-01&to=2026-12-31
```

Returns:

```json
{
  "submitted": 45,
  "confirmed": 18,
  "falsePositive": 27,
  "detectionRate": 40
}
```

The detection rate is calculated as:

```text
(confirmed / submitted) × 100
```

and rounded to an integer.

## 8.3 Mailing Statistics

```http
GET /api/analytics/mailing?from=2026-01-01&to=2026-12-31
```

Returns information such as:

```json
{
  "totalSent": 120,
  "scheduled": 8
}
```

## 8.4 Time Series

```http
GET /api/analytics/timeseries?from=2026-08-01&to=2026-08-10
```

Returns daily statistics:

```json
[
  {
    "date": "2026-08-01",
    "reports": 3,
    "emailsSent": 12,
    "xpGiven": 45
  },
  {
    "date": "2026-08-02",
    "reports": 2,
    "emailsSent": 8,
    "xpGiven": 30
  }
]
```

This data can be used for frontend charts.

---

# 9. Analytics Dashboard Expansion

The API Service Contract later defined additional analytics functionality intended to support the full dashboard specification.

These endpoints include:

```http
GET /api/analytics/summary
GET /api/analytics/detection-rate-over-time
GET /api/analytics/by-department
GET /api/analytics/at-risk-users
GET /api/analytics/campaigns
```

These expand the original Phase 1 functionality to support:

- KPI deltas.
- Detection rate over time.
- Click rate.
- Department statistics.
- At-risk users.
- Campaign performance.

---

# 10. Analytics Summary

The summary endpoint is:

```http
GET /api/analytics/summary?period=30d
```

Supported periods are:

```text
7d
30d
90d
```

The endpoint provides KPI values and deltas.

The defined KPIs include:

- Detection rate.
- Click rate.
- Total simulations.
- At-risk users.
- Training completion.

Each KPI follows a structure similar to:

```json
{
  "value": 40,
  "delta": 5
}
```

This allows the frontend to display both the current value and its change relative to the relevant comparison period.

---

# 11. Detection Rate Over Time

The dashboard can retrieve detection and click rates over time using:

```http
GET /api/analytics/detection-rate-over-time?period=30d
```

Supported periods are:

```text
7d
30d
90d
```

Each daily result contains:

```json
{
  "date": "2026-09-18",
  "detectionRate": 40,
  "clickRate": 12
}
```

This endpoint is intended to support time-series dashboard charts.

---

# 12. Department Analytics

Department statistics are available through:

```http
GET /api/analytics/by-department?period=30d
```

Each department can contain:

```json
{
  "department": "Finance",
  "sent": 50,
  "reported": 20,
  "detectionRate": 40,
  "clickRate": 15
}
```

This allows the frontend to create department-level comparisons and breakdowns.

---

# 13. At-Risk Users

At-risk users can be retrieved using:

```http
GET /api/analytics/at-risk-users?period=30d&limit=10
```

The endpoint returns users with high click rates.

Example:

```json
{
  "auth0Id": "auth0|alice",
  "name": "Alice Smith",
  "department": "Finance",
  "clickRate": 35,
  "riskLevel": "high"
}
```

The available risk levels are:

```text
high
medium
```

The `limit` parameter controls how many users are returned.

---

# 14. Campaign Analytics

Campaign performance is exposed through:

```http
GET /api/analytics/campaigns
```

Campaign data can contain:

```json
{
  "id": "campaign-123",
  "name": "Quarterly Security Test",
  "status": "active",
  "startDate": "2026-09-01T00:00:00Z",
  "endDate": "2026-09-30T23:59:59Z"
}
```

This functionality is intended to support campaign-level analytics in the frontend.

---

# 15. Comms-Tracking

A separate Comms-Tracking feature has been developed to provide a communication graph for the frontend.

The purpose is to represent communication relationships between users visually.

The API currently exposes one main endpoint:

```http
GET /api/comms/graph?period=30d
```

The `period` parameter specifies the time period for the communication data.

---

# 16. Comms-Tracking Response

The endpoint returns two main arrays:

```text
nodes
edges
```

Example:

```json
{
  "nodes": [
    {
      "id": "auth0|alice",
      "label": "Alice Smith",
      "department": "Finance"
    },
    {
      "id": "auth0|bob",
      "label": "Bob Jones",
      "department": "IT"
    }
  ],
  "edges": [
    {
      "source": "auth0|alice",
      "target": "auth0|bob",
      "weight": 5,
      "lastInteractionAt": "2026-09-18T14:33:21.000Z"
    }
  ]
}
```

---

# 17. Comms-Tracking Nodes

A node represents a user who appears in at least one communication relationship during the selected period.

Each node contains:

| Property | Type | Description |
|---|---|---|
| `id` | `string` | User's unique Auth0 ID |
| `label` | `string` | User's display name |
| `department` | `string` | User's department |

At the current stage, users with no communication relationships are not included in the `nodes` array.

An additional endpoint can be introduced if the frontend needs to display isolated users.

---

# 18. Comms-Tracking Edges

An edge represents communication from one user to another.

Each edge contains:

| Property | Type | Description |
|---|---|---|
| `source` | `string` | Auth0 ID of the sender |
| `target` | `string` | Auth0 ID of the recipient |
| `weight` | `number` | Number of messages sent from source to target |
| `lastInteractionAt` | `string` | Timestamp of the latest interaction |

## 18.1 Edge Weight

The `weight` property represents the **number of messages sent from the source user to the target user**.

For example:

```json
{
  "source": "auth0|alice",
  "target": "auth0|bob",
  "weight": 5
}
```

means that five messages were sent from Alice to Bob during the selected period.

The relationship is directional.

Therefore:

```text
Alice → Bob
```

and:

```text
Bob → Alice
```

are treated as separate communication relationships.

---

# 19. Frontend Integration

The frontend can use the Comms-Tracking response directly with a graph visualization component.

The basic structure is:

```text
Graph Response
├── nodes
│   ├── User A
│   ├── User B
│   └── User C
│
└── edges
    ├── User A → User B
    ├── User B → User C
    └── User A → User C
```

The frontend can use:

- `nodes[].id` to uniquely identify users.
- `nodes[].label` to display user names.
- `nodes[].department` for department information or filtering.
- `edges[].source` to identify the sender.
- `edges[].target` to identify the recipient.
- `edges[].weight` to determine communication strength.
- `edges[].lastInteractionAt` to display the latest interaction.

---

# 20. Webhook Integration

The API contract also defines an endpoint for receiving Resend webhook events:

```http
POST /api/webhook/create
```

The endpoint is public and does not use the standard JWT authentication mechanism.

It expects a `svix-id` header and a JSON payload containing information such as:

```json
{
  "type": "email.sent",
  "created_at": "2026-09-18T14:33:21.000Z",
  "data": {
    "email_id": "email-123",
    "message_id": "message-123"
  }
}
```

The endpoint returns:

```text
201
```

when the webhook has been processed successfully.

---

# 21. Overall Architecture

The recent work establishes a clearer relationship between the frontend, API Gateway, and backend services.

The general flow is:

```text
                    ┌─────────────────┐
                    │    Frontend     │
                    └────────┬────────┘
                             │
                             │ REST API
                             ▼
                    ┌─────────────────┐
                    │   API Gateway   │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
          ▼                  ▼                  ▼
     Accounts            Analytics        Comms-Tracking
     Service              Service             Service
          │                  │                  │
          │                  │                  │
          └──────────┬───────┴──────────────────┘
                     │
                     │ Events
                     ▼
                  RabbitMQ
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
     Mailing       Reports     Education
      Service      Service      Service
        │            │            │
        └────────────┼────────────┘
                     │
                     ▼
                  XP / Events
```

---

# 22. Current Frontend Capabilities

Based on the recent API work, the frontend can consume backend functionality for:

### Authentication

- User registration.
- User login.
- JWT authentication.
- Current-user information.
- Role-based access.

### Phishing Simulations

- Phishing email template creation.
- Email sending.
- Batch email functionality.

### Reporting

- User-submitted phishing reports.
- Report statistics.
- Detection rate calculations.

### Education

- Education assignments.
- Education completion tracking.

### Gamification

- XP tracking.
- XP leaderboard.
- Per-user XP statistics.

### Analytics

- KPI summaries.
- Detection rate.
- Click rate.
- Simulation totals.
- Training completion.
- Department breakdowns.
- At-risk users.
- Campaign information.
- Time-series analytics.

### Communication Tracking

- Communication graph.
- User nodes.
- Directional communication edges.
- Message counts.
- Last interaction timestamps.

---

# 23. Current Limitations

Several areas are still dependent on additional backend functionality or future development.

## 23.1 Isolated Communication Users

The current Comms-Tracking graph only returns users who appear on at least one communication edge.

Users with no communication relationships are therefore excluded.

A separate endpoint may be added if isolated users need to be displayed.

## 23.2 Click Tracking

Analytics functionality such as:

- Click Rate.
- At-Risk Users.
- Click Rate over time.

depends on reliable link-click tracking events.

The intended event structure includes:

```text
link.clicked
```

Once available, Analytics can ingest these events.

## 23.3 Campaigns

Campaign-level analytics depends on campaign support in the Mailing Service.

Once Campaign entities are available upstream, Analytics can aggregate data by campaign.

## 23.4 Department Data

Department-based analytics requires user department information to be available to the Analytics Service.

This can be achieved through user-data mirroring or integration with the Accounts Service.

---

# 24. Development Direction

The recent work has moved the project toward a more complete analytics and frontend integration layer.

The main development areas are:

1. **Maintain the API Service Contract**
   - Keep frontend and backend interfaces synchronized.
   - Version breaking changes.
   - Keep OpenAPI definitions updated.

2. **Expand Analytics**
   - Continue integrating click tracking.
   - Support department-level analytics.
   - Support campaign analytics.
   - Improve time-series reporting.

3. **Complete Comms-Tracking**
   - Continue providing graph data to the frontend.
   - Consider support for isolated users.
   - Ensure communication relationships remain directional and accurately weighted.

4. **Improve Frontend Integration**
   - Connect dashboard components to the defined API endpoints.
   - Use consistent authentication and error handling.
   - Visualize analytics and communication data using the defined response structures.

---

# 25. Summary

The recent PhishShield development has focused on creating a consistent and well-defined interface between the backend services and frontend.

The **API Service Contract** establishes the agreed structure for authentication, endpoints, schemas, and errors.

The **Analytics Service** aggregates events from the backend and exposes dashboard-oriented statistics such as detection rates, click rates, simulations, training completion, department statistics, at-risk users, and campaigns.

The **Comms-Tracking Service** provides a graph-based representation of communication between users, where nodes represent users and directional edges represent message flow. The edge `weight` represents the number of messages sent from the source to the target.

Together, these components provide the frontend with the APIs required to build the main PhishShield administration, analytics, and communication-visualization functionality.