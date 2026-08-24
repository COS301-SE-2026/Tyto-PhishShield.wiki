<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Analytics Service – Full Feature Set (Current)</h1><p>The Analytics Service provides aggregated statistics about phishing simulations, user reports, education completions, XP, click tracking, campaigns, and department breakdowns. It is part of the <strong>PhishShield microservices backend</strong> and powers the <strong>Analytics Dashboard</strong> requested by the frontend team.</p><h2>1. Architecture &amp; Data Flow</h2><p>The Analytics Service <strong>does not</strong> need to be called directly to record data. It listens to events published by other services via RabbitMQ and maintains a local event store, as well as dedicated tables for users, campaigns, clicks, and simulation sends.</p><h3>Event Sources</h3><ul><li><p><strong>Accounts Service</strong> – publishes <code inline="">user.created</code>, <code inline="">user.updated</code>, and <code inline="">user.deleted</code> on <code inline="">accounts-event-exchange</code>.</p><ul><li><p>Analytics mirrors user data into <code inline="">analytics_users</code> for department-based analysis and at-risk user lists.</p></li></ul></li><li><p><strong>Mailing Service</strong> (including the former Waves Service) – publishes mailing events on <code inline="">mailing-event-exchange</code>:</p><ul><li><p><code inline="">mailing.send</code> / <code inline="">mailing.schedule</code> for single emails. These events include <code inline="">auth0Id</code>.</p></li><li><p><code inline="">mailing.batch_send</code> / <code inline="">mailing.batch_schedule</code> for batch sends. Entries include <code inline="">auth0Id</code>, <code inline="">waveId</code>, and <code inline="">emailId</code>.</p></li><li><p>Also publishes wave lifecycle events on <code inline="">waves-event-exchange</code>:</p><ul><li><p><code inline="">wave.created</code></p></li><li><p><code inline="">wave.updated</code></p></li><li><p><code inline="">wave.completed</code></p></li></ul></li><li><p>Analytics stores every individual send in <code inline="">simulation_sends</code>, keyed by <code inline="">emailId</code>, so that click events can be attributed to the correct user and campaign.</p></li></ul></li><li><p><strong>Report Service</strong> – publishes <code inline="">report.submitted</code> on <code inline="">report-event-exchange</code>.</p><ul><li><p>Analytics counts submitted reports and, via <code inline="">xp.give</code> events, infers confirmed phishing reports.</p></li></ul></li><li><p><strong>Education Service</strong> – publishes <code inline="">education.assign</code> and <code inline="">education.completed</code>.</p><ul><li><p>Analytics counts false-positive reports, education assignments, and education completions.</p></li></ul></li><li><p><strong>XP Service</strong> – publishes <code inline="">xp.give</code> and <code inline="">xp.given</code> on <code inline="">xp-event-exchange</code>.</p><ul><li><p>When the reason includes <code inline="">"phishing"</code>, Analytics marks the report as confirmed.</p></li><li><p>When the reason includes <code inline="">"compromised"</code>, Analytics records a click event as a fallback for cases where the Resend webhook may not have been received.</p></li></ul></li><li><p><strong>Resend Webhook</strong> (via API Gateway) – forwards <code inline="">email.clicked</code> events to Analytics' <code inline="">/email-status/create</code> endpoint.</p><ul><li><p>The <code inline="">EmailStatusController</code> calls <code inline="">recordClickFromEmailId</code>, which creates a <code inline="">ClickEvent</code> linked to the correct user and campaign using <code inline="">simulation_sends</code>.</p></li></ul></li></ul><p>All aggregated data is queried via a REST API exposed through the API Gateway.</p><h2>2. Authentication &amp; Access</h2><ul><li><p>All analytics endpoints are <strong>JWT protected</strong>.</p></li><li><p>Required role: <strong>analyst</strong> or <strong>admin</strong> (enforced by the API Gateway's <code inline="">RolesGuard</code>).</p></li><li><p>Include the JWT in the <code inline="">Authorization</code> header as <code inline="">Bearer &lt;token&gt;</code>.</p></li></ul><h2>3. Base URL</h2><p>All Analytics endpoints are accessed through the API Gateway:</p><pre><code class="language-text">http(s)://&lt;gateway-host&gt;/api/analytics
</code></pre><p>For local development:</p><pre><code class="language-text">http://localhost:3001/api/analytics
</code></pre><p>Adjust the port if your API Gateway runs on a different port.</p><h2>4. Available Endpoints</h2><h3>4.1 Summary – KPI Cards with Deltas</h3><pre><code class="language-http">GET /api/analytics/summary?period=7d|30d|90d
</code></pre><p>The <code inline="">period</code> parameter is optional and defaults to <code inline="">30d</code>.</p><h4>Response</h4><pre><code class="language-json">{
  "detectionRate": {
    "value": 40,
    "delta": -5
  },
  "clickRate": {
    "value": 12,
    "delta": 3
  },
  "totalSimulations": {
    "value": 120,
    "delta": 20
  },
  "atRiskUsers": {
    "value": 8,
    "delta": -2
  },
  "trainingCompletion": {
    "value": 55,
    "delta": 10
  }
}
</code></pre><h4>Notes</h4><ul><li><p><code inline="">value</code> is the current period's metric.</p></li><li><p><code inline="">delta</code> is the percentage change compared to the previous period of equal length.</p></li></ul><h3>4.2 Detection Rate &amp; Click Rate Over Time</h3><pre><code class="language-http">GET /api/analytics/detection-rate-over-time?period=7d|30d|90d
</code></pre><p>Returns daily buckets for the requested period.</p><h4>Response</h4><pre><code class="language-json">[
  {
    "date": "2026-08-01",
    "detectionRate": 50,
    "clickRate": 10
  },
  {
    "date": "2026-08-02",
    "detectionRate": 66.67,
    "clickRate": 20
  }
]
</code></pre><h3>4.3 Department Breakdown</h3><pre><code class="language-http">GET /api/analytics/by-department?period=7d|30d|90d
</code></pre><h4>Response</h4><pre><code class="language-json">[
  {
    "department": "Finance",
    "sent": 30,
    "reported": 12,
    "detectionRate": 42.86,
    "clickRate": 15
  },
  {
    "department": "IT &amp; Security",
    "sent": 20,
    "reported": 5,
    "detectionRate": 60,
    "clickRate": 25
  }
]
</code></pre><h4>Field Definitions</h4><ul><li><p><code inline="">sent</code> = number of phishing emails sent to users in that department.</p></li><li><p><code inline="">reported</code> = number of reports submitted by users in that department.</p></li><li><p><code inline="">detectionRate</code> = <code inline="">confirmed / reported * 100</code> if <code inline="">reported &gt; 0</code>.</p></li><li><p><code inline="">clickRate</code> = <code inline="">clicks / sent * 100</code> if <code inline="">sent &gt; 0</code>.</p></li></ul><h3>4.4 At-Risk Users</h3><pre><code class="language-http">GET /api/analytics/at-risk-users?period=7d|30d|90d&amp;limit=10
</code></pre><p>The <code inline="">limit</code> parameter is optional and defaults to <code inline="">10</code>.</p><h4>Response</h4><pre><code class="language-json">[
  {
    "auth0Id": "auth0|abc123",
    "name": "John Doe",
    "department": "Finance",
    "clickRate": 80,
    "riskLevel": "high"
  }
]
</code></pre><h4>Field Definitions</h4><ul><li><p><code inline="">clickRate</code> = percentage of simulated emails that the user clicked.</p></li><li><p><code inline="">riskLevel</code> = <code inline="">high</code> if <code inline="">clickRate &gt; 60</code>, otherwise <code inline="">medium</code>.</p></li></ul><h3>4.5 Campaign Performance</h3><pre><code class="language-http">GET /api/analytics/campaigns
</code></pre><p>Returns all campaigns (waves) ordered by start date in descending order.</p><p>Campaigns with an <code inline="">endDate</code> in the past are automatically marked as <code inline="">completed</code>.</p><h4>Response</h4><pre><code class="language-json">[
  {
    "id": "wave-uuid",
    "name": "Summer Phishing Wave",
    "status": "completed",
    "targetDepartments": [
      "Finance",
      "HR"
    ],
    "startDate": "2026-08-01T09:00:00.000Z",
    "endDate": "2026-08-10T17:00:00.000Z",
    "createdBy": "auth0|admin"
  }
]
</code></pre><h3>4.6 Overview – Legacy / Raw Counts</h3><pre><code class="language-http">GET /api/analytics/overview
</code></pre><p>Returns raw totals for simple counters.</p><p>The frontend should <strong>prefer <code inline="">/summary</code></strong> for the dashboard KPI cards.</p><h4>Response</h4><pre><code class="language-json">{
  "totalEmailsSent": 120,
  "totalReports": 45,
  "confirmedPhishing": 18,
  "falsePositives": 27,
  "totalXpGiven": 350,
  "educationAssigned": 27,
  "educationCompleted": 15
}
</code></pre><h3>4.7 Report Statistics – Optional Date Range</h3><pre><code class="language-http">GET /api/analytics/reports?from=2026-01-01&amp;to=2026-12-31
</code></pre><p>Both <code inline="">from</code> and <code inline="">to</code> are optional ISO date strings.</p><h4>Response</h4><pre><code class="language-json">{
  "submitted": 45,
  "confirmed": 18,
  "falsePositive": 27,
  "detectionRate": 40
}
</code></pre><h3>4.8 Mailing / Simulation Statistics</h3><pre><code class="language-http">GET /api/analytics/mailing?from=2026-01-01&amp;to=2026-12-31
</code></pre><p>Both <code inline="">from</code> and <code inline="">to</code> are optional ISO date strings.</p><h4>Response</h4><pre><code class="language-json">{
  "totalSent": 120,
  "scheduled": 8
}
</code></pre><h3>4.9 Time Series – Legacy</h3><pre><code class="language-http">GET /api/analytics/timeseries?from=2026-08-01&amp;to=2026-08-10
</code></pre><p>Returns daily counts of reports, emails sent, and XP given.</p><h3>4.10 Leaderboard – Top Users by XP</h3><pre><code class="language-http">GET /api/analytics/leaderboard?limit=5
</code></pre><p>The <code inline="">limit</code> parameter is optional and defaults to <code inline="">10</code>.</p><h3>4.11 Per-User Statistics</h3><pre><code class="language-http">GET /api/analytics/users/:auth0Id
</code></pre><p>Returns analytics for the specified user.</p><h2>5. Comparison with Original Frontend Specification</h2><p>The Analytics Service now implements the main features requested by the original frontend specification.</p>
Feature from Specification | Current Status | Notes
-- | -- | --
Total Simulations KPI | ✅ Available | /summary → totalSimulations
Detection Rate KPI | ✅ Available | /summary → detectionRate
Click Rate KPI | ✅ Available | /summary → clickRate (uses Resend webhook + XP fallback)
At-Risk Users | ✅ Available | /at-risk-users
Training Completion % KPI | ✅ Available | /summary → trainingCompletion
KPI Deltas | ✅ Available | /summary returns value and delta
Line Chart: Detection Rate Over Time | ✅ Available | /detection-rate-over-time
Department Breakdown | ✅ Available | /by-department
Campaign Performance Table | ✅ Available | /campaigns (data from waves)

<h2>6. Integration Notes</h2><ul><li><p><strong>No polling needed</strong> — the frontend should call these endpoints on page load or on user-triggered refresh. Data is updated asynchronously.</p></li><li><p><strong>JWT token</strong> — use the same Auth0 token and send it with every request.</p></li><li><p><strong>Error handling</strong>:</p><ul><li><p><code inline="">401</code> means the user should be redirected to login.</p></li><li><p><code inline="">403</code> means the authenticated user does not have the required role.</p></li><li><p><code inline="">5xx</code> errors should display a generic error message. Backend logs should be checked for details.</p></li></ul></li><li><p>All analytics endpoints are gated at the API Gateway using <code inline="">RolesGuard</code>, requiring either the <code inline="">admin</code> or <code inline="">analyst</code> role.</p></li></ul><h2>7. Future Improvements</h2><p>Although the main dashboard features are now implemented, several enhancements are possible.</p><h3>7.1 Campaign-Specific Metrics</h3><p>Extend <code inline="">/campaigns</code> to include aggregate statistics such as:</p><ul><li><p>Total emails sent.</p></li><li><p>Total clicks.</p></li><li><p>Total reports.</p></li><li><p>Detection rate.</p></li><li><p>Click rate.</p></li></ul><h3>7.2 More Granular At-Risk Detection</h3><p>The current at-risk calculation is primarily based on click rate.</p><p>Future versions could incorporate:</p><ul><li><p>Time-to-click.</p></li><li><p>Multiple clicks by the same user.</p></li><li><p>Number of phishing simulations clicked.</p></li><li><p>Historical user behaviour.</p></li><li><p>Repeated failures across campaigns.</p></li></ul><h3>7.3 Webhook Reliability</h3><p>Ensure that Resend webhooks are consistently delivered and processed.</p><p>The existing XP fallback already provides additional coverage for cases where the Resend webhook is not received.</p><h3>7.4 Enhanced User-Level Detail</h3><p>Add an endpoint that provides a user's complete analytics history, including:</p><ul><li><p>Click history.</p></li><li><p>Report history.</p></li><li><p>Campaign participation.</p></li><li><p>Detection rate over time.</p></li><li><p>Education assignments and completions.</p></li><li><p>XP history.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>