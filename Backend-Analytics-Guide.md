# Analytics Service – Phase 1 (Current State)

The Analytics Service provides aggregated statistics about phishing simulations, user reports, education completions, and XP. It is part of the **PhishShield microservices backend** and is designed to power the **Analytics Dashboard** requested by the frontend team (see original specification).

## 1. Architecture & Data Flow

The Analytics Service **does not** need to be called directly to record data. It listens to events published by other services via RabbitMQ and automatically builds a local event store.

- **Mailing Service** publishes `mailing.send` / `mailing.batch_send` events → Analytics counts emails sent.
- **Report Service** publishes `report.submitted` events → Analytics counts submitted reports.
- **XP Service** (via Report/Education) publishes `xp.give` → Analytics counts XP awarded and infers confirmed phishing reports.
- **Education Service** publishes `education.assign` and `education.completed` → Analytics counts false-positive reports, education assignments, and completions.

All aggregated data is queried via a REST API exposed through the API Gateway.

## 2. Authentication & Access

- All endpoints are **JWT protected**.
- Required role: **analyst** or **admin** (enforced by the API Gateway roles guard).
- Include the JWT in the `Authorization` header as `Bearer <token>`.

## 3. Base URL

All Analytics endpoints are accessed through the API Gateway:

```text
http(s)://<gateway-host>/api/analytics
```

For local development:

```text
http://localhost:3001/api/analytics
```

Adjust the port if your API Gateway runs on a different port.

## 4. Available Endpoints (Phase 1)

### 4.1 Overview – KPI Totals

```http
GET /api/analytics/overview
```

#### Response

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

#### Notes

- `totalEmailsSent` = sum of all single and batch sends.
- `totalReports` = number of submitted reports (any status).
- `confirmedPhishing` = reports where the email was a simulated phish (confirmed by the system).
- `falsePositives` = reports where the email was **not** a simulation; these automatically triggered education assignments.
- `educationAssigned` = number of education assignments created (equals false positives count).
- `educationCompleted` = number of assignments that have been finished (regardless of pass/fail).
- This endpoint returns raw counts — no percentages or deltas. The frontend can calculate detection rate using `/reports` if needed.

### 4.2 Report Statistics (with Optional Date Range)

```http
GET /api/analytics/reports?from=2026-01-01&to=2026-12-31
```

Both `from` and `to` are optional ISO date strings.

#### Response

```json
{
  "submitted": 45,
  "confirmed": 18,
  "falsePositive": 27,
  "detectionRate": 40
}
```

- `detectionRate` = `(confirmed / submitted) * 100`, rounded to an integer.
- `detectionRate` is `0` if there are no reports.

### 4.3 Mailing / Simulation Statistics

```http
GET /api/analytics/mailing?from=2026-01-01&to=2026-12-31
```

#### Response

```json
{
  "totalSent": 120,
  "scheduled": 8
}
```

- `scheduled` = emails scheduled for future delivery via Resend's `scheduledAt` property.

### 4.4 Time Series (for Charts)

```http
GET /api/analytics/timeseries?from=2026-08-01&to=2026-08-10
```

Both dates are **required**. The endpoint returns daily buckets.

#### Response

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

- `reports` = reports submitted on that day.
- `emailsSent` = emails sent on that day (single + batch).
- `xpGiven` = total XP awarded on that day.

You can currently use this endpoint for a line chart showing reports, emails sent, and XP.

**Detection rate over time is not yet included.** It can be approximated by combining the `/timeseries` and `/reports` data for the same period client-side.

### 4.5 Leaderboard (Top Users by XP)

```http
GET /api/analytics/leaderboard?limit=5
```

The `limit` parameter is optional and defaults to `10`.

#### Response

```json
[
  {
    "auth0Id": "auth0|abc123",
    "email": "user@example.com",
    "totalXp": 120,
    "reportCount": 8
  }
]
```

### 4.6 Per-User Statistics

```http
GET /api/analytics/users/:auth0Id
```

#### Response

```json
{
  "reports": 5,
  "confirmed": 2,
  "falsePositive": 3,
  "totalXp": 50,
  "educationCompleted": 1
}
```

## 5. Comparison with Original Frontend Specification

The original document requested a full analytics dashboard with KPIs, detection-rate chart, department breakdown, at-risk users, and campaign performance.

This is a phased project. The following table shows what **Phase 1** delivers and what remains to be built.

| Feature from Specification | Phase 1 Status | Notes |
|---|---|---|
| **Total Simulations KPI** | ✅ Available | `/overview` → `totalEmailsSent` |
| **Detection Rate KPI** | ✅ Available | `/reports` → `detectionRate` |
| **Click Rate KPI** | ❌ Not yet | Click tracking does not exist in any service. |
| **At-Risk Users** (high click rate) | ❌ Not yet | Depends on click tracking. |
| **Training Completion % KPI** | ⚠️ Partial | `/overview` provides `educationCompleted` count, but no total assigned per user to compute percentage. The frontend can use `educationAssigned` and `educationCompleted` to calculate overall completion rate if desired. |
| **KPI Deltas** (vs. previous period) | ❌ Not yet | All endpoints return current-period data only. Deltas must be calculated client-side or added in a future endpoint. |
| **Line Chart: Detection Rate Over Time** | ⚠️ Partial | `/timeseries` provides reports/emails/XP per day. Detection rate per day can be derived by also calling `/reports` for the same period and merging the data. There is not yet a dedicated endpoint. |
| **Department Breakdown** | ❌ Not yet | User department information is not stored in the Analytics Service. This requires either fetching data from the Accounts Service or mirroring user data, planned for Phase 2/3. |
| **Campaign Performance Table** | ❌ Not yet | No Campaign entity exists upstream. Blocked until the Mailing Service adds campaign support. |

## 6. Integration Notes

- **No polling needed** — the frontend should call these endpoints on page load or on user-triggered refresh. Data is updated asynchronously behind the scenes.
- **JWT token** — use the same token the user obtained via Auth0 login. Ensure it is sent with every request.
- **Error handling** — in case of a `401`, redirect to login. `5xx` errors should show a generic error message. Backend logs will contain the details.

## 7. Roadmap (What's Next)

1. **Phase 2 – Add department information**
   - A small mirror table of users, populated from Accounts Service events, will allow department breakdowns and richer per-user statistics.

2. **Click tracking**
   - Once the Mailing and Report Services support link-click events, Analytics will ingest `link.clicked` events, enabling:
     - Click Rate KPI
     - At-Risk Users list
     - Click Rate over time in charts

3. **Campaigns**
   - After the Mailing Service introduces a Campaign entity, Analytics will aggregate statistics by campaign.

4. **Enhanced endpoints**
   - Add dedicated endpoints for:
     - `detection-rate-over-time`
     - `department-breakdown`
     - `at-risk-users`
   - Add deltas where applicable.