# Frontend Guide for Comms-Tracking

## 1. Overview

The Comms-Tracking service provides communication graph data for the frontend.

The graph represents communication between users in the system. Users are represented as **nodes**, while communication between users is represented as **edges**.

The service currently exposes a single endpoint for retrieving the communication graph.

## 2. Endpoint

### Get Communication Graph

```http
GET /api/comms/graph?period=30d
```

The `period` query parameter specifies the time period for which communication data should be retrieved.

Example:

```http
GET /api/comms/graph?period=30d
```

## 3. Response Format

The endpoint returns an object containing two arrays:

- `nodes` — users included in the communication graph.
- `edges` — communication relationships between users.

### Example Response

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

## 4. Nodes

Each node represents a user who appears in at least one communication relationship within the selected period.

### Node Properties

| Property | Type | Description |
|---|---|---|
| `id` | `string` | The user's unique Auth0 ID. |
| `label` | `string` | The user's display name. |
| `department` | `string` | The user's department. |

### Example

```json
{
  "id": "auth0|alice",
  "label": "Alice Smith",
  "department": "Finance"
}
```

### Isolated Users

At the current stage, the endpoint only returns users who appear on at least one edge.

This means that a user with no recorded communication during the selected period will not currently appear in the `nodes` array.

If isolated users need to be displayed in the frontend, Comms-Tracking can provide an endpoint that returns users who have no communication edges.

## 5. Edges

Each edge represents communication from one user to another.

### Edge Properties

| Property | Type | Description |
|---|---|---|
| `source` | `string` | The Auth0 ID of the user who sent the messages. |
| `target` | `string` | The Auth0 ID of the user who received the messages. |
| `weight` | `number` | The number of messages sent from `source` to `target`. |
| `lastInteractionAt` | `string` | The timestamp of the most recent interaction between the two users. |

### Example

```json
{
  "source": "auth0|alice",
  "target": "auth0|bob",
  "weight": 5,
  "lastInteractionAt": "2026-09-18T14:33:21.000Z"
}
```

### Edge Weight

The `weight` property represents the **number of messages sent from the source user to the target user**.

For example:

```json
{
  "source": "auth0|alice",
  "target": "auth0|bob",
  "weight": 5
}
```

means that Alice sent **5 messages to Bob** during the selected period.

The weight is directional. Therefore:

```text
Alice → Bob
```

and

```text
Bob → Alice
```

represent separate communication relationships.

## 6. Using the Data in the Frontend

The response can be passed directly into a graph visualization component.

The basic structure is:

```text
Response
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

- `nodes[].id` to uniquely identify each user.
- `nodes[].label` as the displayed user name.
- `nodes[].department` to display or filter users by department.
- `edges[].source` to identify the sender.
- `edges[].target` to identify the recipient.
- `edges[].weight` to determine the strength of the connection.
- `edges[].lastInteractionAt` to display the most recent interaction.

## 7. Example Frontend Request

```javascript
const response = await fetch(
  "/api/comms/graph?period=30d",
  {
    headers: {
      Authorization: `Bearer ${token}`
    }
  }
);

const graphData = await response.json();
```

The resulting `graphData` object will contain:

```javascript
graphData.nodes;
graphData.edges;
```

These can then be passed to the graph visualization library used by the frontend.

## 8. Summary

The Comms-Tracking graph API currently consists of one endpoint:

```http
GET /api/comms/graph?period=30d
```

It returns:

```text
nodes
└── Users involved in at least one communication

edges
└── Communication between users
    ├── source
    ├── target
    ├── weight
    └── lastInteractionAt
```

The key points for frontend integration are:

1. **Nodes represent users involved in communication.**
2. **Edges represent directional communication between users.**
3. **`weight` is the number of messages sent from `source` to `target`.**
4. **`lastInteractionAt` is the timestamp of the latest interaction.**
5. **Users with no communication edges are currently excluded from the response.**
6. **An additional endpoint can be provided if isolated users need to be displayed.**