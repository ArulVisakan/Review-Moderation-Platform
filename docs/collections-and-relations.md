# Collections and Relations (the project's "ER diagram")

The Review Moderation Platform stores its data in **2 primary collections** in the `review_moderation` database. This page describes each collection's fields, how documents refer to one another, the important indexes, and how the review moderation workflow uses the data. It is the MongoDB version of an ER diagram.

## 1. Collection overview

| Collection | What it holds | Main purpose |
|---|---|---|
| `users` | USER and MODERATOR accounts | Registration, login, identity and role-based access |
| `reviews` | Reviews submitted by users | Review content, item details and moderation status |

Both account types are stored in `users`. The `role` field distinguishes `USER` from `MODERATOR`. A separate moderator collection is not required for this assignment.

## 2. Why each collection exists

| Collection | Why it exists (its job) | Without it | Written when | Read when |
|---|---|---|---|---|
| `users` | Knows who can log in and which role they have. Stores account details and a securely hashed password. | No registration, login, identity or role-based access control. | Registration; account updates; login metadata if maintained. | Login; JWT/security checks; loading the current user's profile; checking review ownership and moderator permissions. |
| `reviews` | Stores each submitted review, the item being reviewed, its current status and moderation details. | There is nothing for users to track or moderators to approve/reject. | User submits a review; moderator approves or rejects it. | User's own review list; moderator's review queue; review details and status. |

## 3. Fields in each collection

### `users`

| Field | Type | Key / rule | Description |
|---|---|---|---|
| `_id` | ObjectId | PK | MongoDB document identifier |
| `name` | String | Required | Account holder's name |
| `email` | String | Required, unique | Login email; store in normalized lowercase form |
| `passwordHash` | String | Required | BCrypt password hash; never store or return the plain password |
| `role` | String | Required | `USER` or `MODERATOR` |
| `createdAt` | Date | Required | Account creation time |
| `updatedAt` | Date | Optional | Last account update time |

Sample document:

```json
{
  "_id": "ObjectId(...)",
  "name": "Arul",
  "email": "arul@example.com",
  "passwordHash": "$2a$10$...",
  "role": "USER",
  "createdAt": "2026-12-02T09:00:00Z",
  "updatedAt": "2026-12-02T09:00:00Z"
}
```

A moderator account has the same fields; its `role` is `MODERATOR`.

### `reviews`

| Field | Type | Key / rule | Description |
|---|---|---|---|
| `_id` | ObjectId | PK | Unique review identifier |
| `userId` | ObjectId | FK-like reference to `users._id`; required | User who submitted the review |
| `itemId` | String | Required | Stable identifier of the item being reviewed |
| `itemName` | String | Required | Display name of the reviewed item |
| `rating` | Integer | Required; recommended range 1–5 | Rating given by the user |
| `reviewText` | String | Required | Review content |
| `status` | String | Required | `PENDING`, `APPROVED` or `REJECTED` |
| `submittedAt` | Date | Required | Review submission time |
| `moderatorId` | ObjectId | Optional reference to `users._id` | Moderator who made the latest decision |
| `moderatedAt` | Date | Optional | Time of the latest moderation decision |
| `rejectionReason` | String | Optional | Explanation when a review is rejected |

Sample document before moderation:

```json
{
  "_id": "ObjectId(...)",
  "userId": "ObjectId(...)",
  "itemId": "PRODUCT101",
  "itemName": "Samsung Galaxy S25",
  "rating": 5,
  "reviewText": "Excellent product!",
  "status": "PENDING",
  "submittedAt": "2026-12-02T09:00:00Z",
  "moderatorId": null,
  "moderatedAt": null,
  "rejectionReason": null
}
```

After a moderator approves the review, `status` becomes `APPROVED`, and `moderatorId` and `moderatedAt` are populated. For a rejected review, `status` becomes `REJECTED`; `rejectionReason` can also be populated.

## 4. The diagram

### How to read it

- A **box** represents a MongoDB collection.
- `PK` means the document's primary identifier (`_id`).
- `FK` means an application-level reference to another collection's `_id`. MongoDB does not enforce foreign keys automatically.
- `UK` means a unique index.
- The `userId` and `moderatorId` fields in `reviews` refer to documents in `users`.

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash
        string role "USER, MODERATOR"
        date createdAt
        date updatedAt
    }

    REVIEWS {
        ObjectId _id PK
        ObjectId userId FK
        string itemId
        string itemName
        int rating
        string reviewText
        string status "PENDING, APPROVED, REJECTED"
        date submittedAt
        ObjectId moderatorId FK
        date moderatedAt
        string rejectionReason
    }

    USERS ||--o{ REVIEWS : "1:M submitted by userId"
    USERS o|--o{ REVIEWS : "1:M moderated by moderatorId"
```

## 5. Every relation, one row each

| # | Relation | Type | Field in `reviews` | Meaning |
|---|---|---|---|---|
| 1 | users → reviews (submitter) | **1:M** | `reviews.userId` | Each review has exactly one submitting user; a user can submit zero or many reviews. |
| 2 | users → reviews (moderator) | **1:M** | `reviews.moderatorId` | A review has zero or one moderator recorded; a moderator can moderate zero or many reviews. It is `null` while the review is pending. |

### 1:M: user and submitted reviews

One user can submit multiple reviews, but each review belongs to one user. The `userId` reference is stored on the review document.

Example: Arul can submit a review for Product A and another for Product B. Both review documents store Arul's user ID.

### 1:M: moderator and moderated reviews

One moderator can decide many reviews. Each review records the moderator who made its latest decision through `moderatorId`. A pending review has no moderator decision yet, so this field is `null`.

## 6. Reference choices: why the data is stored this way

| Data | Choice | Why |
|---|---|---|
| Review submitter | **Reference** (`userId`) | A user may submit many reviews. The reference supports finding only the logged-in user's reviews without duplicating account credentials in every review. |
| Moderating user | **Reference** (`moderatorId`) | A moderator may decide many reviews. The reference identifies who made the latest decision. |
| Item information | **Stored in the review** (`itemId`, `itemName`) | The assignment does not require a separate product catalogue. Keeping the item identifier and display name in the review is sufficient for this scope. |
| Moderation status | **Stored in the review** (`status`) | The user's dashboard and moderator queue can read the current status directly from the database. |

The assignment requires the user to see their own reviews and their status, and the moderator to view all submitted reviews and approve or reject them. The references above support those operations.

## 7. Important indexes and business rules

### Unique email

Each account must have a unique email address. Normalize the email (for example, trim spaces and convert it to lowercase) before saving, and enforce uniqueness with a database index.

```javascript
db.users.createIndex({ email: 1 }, { unique: true })
```

### Critical rule: prevent duplicate reviews

A user must not submit more than one review for the same item. Enforce this in the backend and with a compound unique index on `userId` and `itemId`.

```javascript
db.reviews.createIndex(
  { userId: 1, itemId: 1 },
  { unique: true }
)
```

This means:
- The same user cannot review the same item twice.
- Different users can review the same item.
- One user can review different items.

The backend should check for an existing review to return a clear validation message. The unique index is the final protection against duplicate submissions, including simultaneous requests.

### Other validation and security rules

- Hash passwords with BCrypt before storing them.
- Never include `passwordHash` in API responses.
- Validate `role` against `USER` and `MODERATOR`.
- A USER may create reviews and retrieve only reviews whose `userId` matches the authenticated user's ID.
- A MODERATOR may view all reviews and perform approve/reject actions.
- Do not trust `userId` or `moderatorId` supplied by the browser. Derive the authenticated account identity from the validated JWT.
- Only allow valid status transitions from `PENDING` to `APPROVED` or `REJECTED`.

## 8. Main database operations

| Operation | Collection | What the backend does |
|---|---|---|
| Register | `users` | Check unique email, hash password and save account with `USER` role |
| Login | `users` | Verify credentials and issue a JWT containing the account identity and role |
| Submit review | `reviews` | Get user ID from JWT, validate fields, check duplicate and save with `PENDING` status |
| View own reviews | `reviews` | Find documents by the authenticated user's `userId` |
| View all reviews | `reviews` | Allow only `MODERATOR`; retrieve submitted reviews |
| Approve review | `reviews` | Allow only `MODERATOR`; update status and moderation details |
| Reject review | `reviews` | Allow only `MODERATOR`; update status and optional rejection reason |

## 9. Database summary

| Property | Value |
|---|---|
| Database | `review_moderation` |
| Database type | MongoDB (NoSQL) |
| Backend | Spring Boot |
| Data access | Spring Data MongoDB |
| Authentication | JWT |
| Authorization | Role-Based Access Control |
| Primary collections | `users`, `reviews` |
| Unique constraints | `users.email`; `reviews(userId, itemId)` |
| Password storage | BCrypt hash |
| Review status values | `PENDING`, `APPROVED`, `REJECTED` |

## 10. Scope note

This document describes the two primary collections needed for the FSD-04 assignment. A separate `items` collection, a dedicated audit-log collection, or a revoked-token collection may be added if the project requirements are expanded, but they are not necessary to satisfy the core requirements in the assignment brief.

As the Spring Boot models, repositories and indexes are implemented, update this document if the actual field names or database rules change.
