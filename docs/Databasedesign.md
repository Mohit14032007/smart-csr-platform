# Database Design

## Core Entities

### Users

| Field | Type |
|-------|------|
| user_id | INT |
| name | VARCHAR |
| email | VARCHAR |
| password | VARCHAR |
| role | VARCHAR |

---

### NGOs

| Field | Type |
|-------|------|
| ngo_id | INT |
| user_id | INT |
| organization_name | VARCHAR |

---

### Companies

| Field | Type |
|-------|------|
| company_id | INT |
| user_id | INT |
| company_name | VARCHAR |

---

### Campaigns

| Field | Type |
|-------|------|
| campaign_id | INT |
| title | VARCHAR |
| budget | FLOAT |
| ngo_id | INT |

---

### Volunteers

| Field | Type |
|-------|------|
| volunteer_id | INT |
| citizen_id | INT |
| campaign_id | INT |