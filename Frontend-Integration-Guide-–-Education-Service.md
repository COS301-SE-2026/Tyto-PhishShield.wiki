# Frontend Integration Guide – Education Service

This document describes the endpoints and workflow required by the **Education Service** — the phishing-awareness quiz that users must complete after failing a simulation.

---

# Base URL

All requests go through the **API Gateway**:

```text
http://localhost:3001/api
```

---

# Authentication

Every endpoint (except the Microsoft token exchange, which is handled by the Report Service) requires an **Auth0 JWT**.

Include the access token in the `Authorization` header:

```http
Authorization: Bearer <access_token>
```

---

# 1. Create an Education Assignment

**Endpoint**

```http
POST /education/assignments
```

**Authentication:** Required (JWT)

Creates a new quiz assignment for the authenticated user.

The backend automatically selects **3 random questions** from the question bank.

If the user already has a pending assignment, the service returns **409 Conflict**.

## Request

No request body is required.

## Success Response (201)

```json
{
  "id": "uuid-of-the-assignment",
  "auth0Id": "auth0|...",
  "questionIds": [
    "uuid1",
    "uuid2",
    "uuid3"
  ],
  "status": "pending",
  "xpAwarded": 0,
  "completedAt": null,
  "createdAt": "...",
  "updatedAt": "..."
}
```

## Error Responses

| Status | Description |
|---------|-------------|
| 401 | Missing or invalid JWT |
| 409 | User already has a pending assignment |

---

# 2. Get the Current Pending Assignment

**Endpoint**

```http
GET /education/assignment/mine
```

**Authentication:** Required (JWT)

Returns the authenticated user's current pending assignment together with the full question text and answer options.

The correct answers are **not** included.

## Success Response (200)

```json
{
  "id": "uuid-of-assignment",
  "auth0Id": "auth0|...",
  "questionIds": [
    "uuid1",
    "uuid2",
    "uuid3"
  ],
  "status": "pending",
  "xpAwarded": 0,
  "questions": [
    {
      "id": "uuid1",
      "questionText": "What is a common sign of a phishing email?",
      "options": [
        "Option A",
        "Option B",
        "Option C",
        "Option D"
      ],
      "createdAt": "..."
    }
  ],
  "createdAt": "...",
  "updatedAt": "..."
}
```

If no pending assignment exists, the response body is:

```json
null
```

---

# 3. Submit Answers

**Endpoint**

```http
POST /education/answers
```

**Authentication:** Required (JWT)

Submits the selected answer index (0-based) for each question.

## Request Body

```json
{
  "assignmentId": "uuid-of-assignment",
  "answers": [1, 2, 1]
}
```

## Success Response (200)

```json
{
  "passed": true,
  "xpAwarded": 15,
  "correctCount": 2,
  "total": 3,
  "feedback": "Well done! You got 2/3 correct and earned 15 XP back."
}
```

## Error Responses

| Status | Description |
|---------|-------------|
| 400 | Assignment already completed or incorrect number of answers |
| 401 | Missing or invalid JWT |
| 404 | Assignment not found |

## Passing Rules

- Passing threshold: **70%**
- A quiz contains **3 questions**
- Since **2/3 = 66.7%**, the user must answer **all 3 questions correctly** to pass.
- XP is awarded **only when the assignment is passed**.

---

# 4. View Assignment History

**Endpoint**

```http
GET /education/history/mine
```

**Authentication:** Required (JWT)

Returns every assignment belonging to the authenticated user, including pending, passed, and failed assignments.

## Success Response (200)

```json
[
  {
    "id": "uuid",
    "auth0Id": "auth0|...",
    "questionIds": [
      "..."
    ],
    "status": "passed",
    "xpAwarded": 15,
    "completedAt": "...",
    "createdAt": "...",
    "updatedAt": "..."
  }
]
```

---

# 5. Admin / Analyst Endpoints

These endpoints require the **Admin** or **Analyst** role (RBAC support will be added shortly).

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/education/questions` | Add a new question to the question bank |
| GET | `/education/questions` | Retrieve all questions (includes correct answers) |
| GET | `/education/assignments` | Retrieve all assignments (Admin only) |

## Add Question Request

```json
{
  "questionText": "What is phishing?",
  "options": [
    "Option A",
    "Option B",
    "Option C",
    "Option D"
  ],
  "correctOptionIndex": 1
}
```

### Error Responses

| Status | Description |
|---------|-------------|
| 403 | User does not have the required Admin or Analyst role |

---

# 6. Frontend Integration Flow

1. User fails a phishing simulation (clicks a phishing link or fails to report the email).
2. Redirect the user to the Education page.
3. Call:

   ```http
   POST /education/assignments
   ```

4. If the response is **409 Conflict**, the user already has a pending assignment. Continue to the next step.

5. Call:

   ```http
   GET /education/assignment/mine
   ```

6. Display the quiz questions and answer options.

7. When the user submits the quiz, call:

   ```http
   POST /education/answers
   ```

8. Display:
   - Pass/Fail result
   - Feedback message
   - XP earned (if applicable)

9. If the user passed, the **XP Service** automatically awards the XP.

10. (Optional) Display previous quiz history by calling:

```http
GET /education/history/mine
```

---

# 7. Swagger Documentation

Interactive API documentation is available at:

```text
http://localhost:3001/api-docs
```

All endpoints are listed under the **Education** section.

---

# 8. Error Handling

| Status Code | Meaning |
|-------------|---------|
| 200 | Request completed successfully |
| 201 | Assignment created successfully |
| 400 | Bad request (invalid input) |
| 401 | Missing or invalid JWT |
| 403 | Insufficient permissions (Admin/Analyst only) |
| 404 | Resource not found |
| 409 | A pending assignment already exists |
| 500 | Internal server error |

All error responses include a `message` field describing the reason for the error.