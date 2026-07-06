# API Specification

## Authentication

POST /auth/register

POST /auth/login

GET /auth/profile

---

## Campaigns

GET /campaigns

GET /campaigns/{id}

POST /campaigns

PUT /campaigns/{id}

DELETE /campaigns/{id}

---

## Volunteers

POST /campaigns/{id}/volunteer

GET /volunteer/history

---

## Donations

POST /donations

GET /donations/history

---

## Analytics

GET /analytics/platform

GET /analytics/company

GET /analytics/ngo