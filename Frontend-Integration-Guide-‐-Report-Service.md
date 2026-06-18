# Frontend Integration Guide – Report Service (Outlook Add-in)

This document describes the endpoints and workflow required by the Outlook add-in when interacting with the Report Service.

---

# Base URL

All requests are routed through the API Gateway:

```text
http://localhost:3001/api
```

---

# Authentication

- Report submission and retrieval require an **Auth0 JWT**:

```text
Authorization: Bearer <token>
```

- The Microsoft token exchange endpoint is public.

---

# 1. Exchange Microsoft SSO Token

**Endpoint**

```http
POST /report/auth/microsoft
```

**Access:** Public

The Outlook add-in receives a Microsoft token using:

```javascript
Office.auth.getAccessToken()
```

and exchanges it with the backend to obtain the user's verified email address.

## Request

```json
{
  "token": "<Microsoft SSO token>"
}
```

## Success Response (200)

```json
{
  "microsoftId": "...",
  "email": "user@example.com",
  "name": "User Name",
  "tenantId": "..."
}
```

## Error Response (401)

Returned when the Microsoft token is invalid or expired.

---

# 2. Submit a Phishing Report

**Endpoint**

```http
POST /report
```

**Access:** Requires an Auth0 JWT.

This endpoint is called after the add-in has authenticated the user.

## Request

```json
{
  "outlookMessageId": "<Office.context.mailbox.item.itemId>",
  "emailSubject": "<Office.context.mailbox.item.subject>",
  "emailSender": "<Office.context.mailbox.item.from.emailAddress>",
  "emailBody": "<Office.context.mailbox.item.body>",
  "emailReceivedAt": "<Office.context.mailbox.item.dateTimeCreated.toISOString()>",
  "notes": "Optional user comment"
}
```

## Success Response (201)

Returns the saved report object containing fields such as:

- `id` (UUID)
- `auth0Id`
- `reporterEmail`
- `status` (initially `pending`)
- `createdAt`
- `updatedAt`

## Error Response (401)

Returned when the JWT is missing or invalid.

---

# 3. Get Current User's Reports

**Endpoint**

```http
GET /report/mine
```

**Access:** Requires an Auth0 JWT.

## Success Response (200)

Returns an array of report objects with the same structure as those returned by the report submission endpoint.

---

# 4. Admin and Analyst Endpoints

These endpoints require either the **admin** or **analyst** role.

| Method | Endpoint | Description |
|----------|----------|-------------|
| GET | `/report` | List all reports |
| GET | `/report/:id` | Retrieve a single report |
| PATCH | `/report/:id/status` | Update a report's status |

## Update Status Request

```json
{
  "status": "reviewed"
}
```

### Valid Status Values

- `pending`
- `reviewed`
- `confirmed_phishing`
- `false_positive`

## Error Response (403)

Returned when the user does not have sufficient permissions.

---

# 5. Add-in Integration Flow

## Step 1: Obtain Microsoft Token

```javascript
const msToken = await Office.auth.getAccessToken();
```

---

## Step 2: Exchange the Token for User Information

```javascript
const exchangeRes = await fetch('/api/report/auth/microsoft', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    token: msToken,
  }),
});

const { email } = await exchangeRes.json();
```

---

## Step 3: Login or Register

Use the existing Accounts Service endpoints:

```text
POST /api/accounts/auth/login
POST /api/accounts/auth/register
```

If registering, complete the OTP verification flow.

---

## Step 4: Store the Auth0 JWT

```javascript
const loginRes = await fetch('/api/accounts/auth/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    email,
    password,
  }),
});

const { access_token } = await loginRes.json();

localStorage.setItem('token', access_token);
```

---

## Step 5: Submit the Report

```javascript
const reportRes = await fetch('/api/report', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${access_token}`,
  },
  body: JSON.stringify({
    outlookMessageId: Office.context.mailbox.item.itemId,
    emailSubject: Office.context.mailbox.item.subject,
    emailSender: Office.context.mailbox.item.from.emailAddress,
    emailReceivedAt:
      Office.context.mailbox.item.dateTimeCreated.toISOString(),
  }),
});
```

---

# Swagger Documentation

Interactive API documentation is available at:

```text
http://localhost:3001/api-docs
```

All Report Service endpoints are located under the **Reports** section.

---

# Integration Summary

The Outlook add-in workflow is:

1. Obtain a Microsoft SSO token.
2. Exchange the token for the user's verified email.
3. Authenticate with the Accounts Service.
4. Store the returned Auth0 JWT.
5. Submit phishing reports using the Report Service.