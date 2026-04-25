# REST API Design

1. Mindset

Why design first?
- Think high level
- Cover most cases
- Reduce resources
- Better team coordination

Core mindset:
- Scalable
- Consistency
- Inspect everything
- Trade-offs

---

2. REST Conventions

HTTP Methods:
- GET: Read
- POST: Create
- PUT: Update full
- PATCH: Update partial
- DELETE: Delete

Properties:
- Safety: does not change data
- Idempotency: same request -> same result

---

REST Rules:
- Use nouns
- Use plural
- Use nesting
- Use versioning
- URL: slug-case
- Body: snake_case

Example:
/api/v1/posts/{post_id}/comments

---

Pagination:

Page:
GET /users?page=0&size=10

Offset:
GET /users?offset=0&limit=10

Problems:
- Slow with large data
- Data shift when delete

Solutions:
- Deferred join
- Cursor:
SELECT * FROM users WHERE id > last_id LIMIT 10

---

Sorting:

GET /products?sort=price:asc,name:desc
GET /products?sort=+price,-name

---

Relations:

One-to-Many:
GET /articles/123/comments

Many-to-Many:
GET  /classes/{class_id}/students
POST /classes/{class_id}/students/{student_id}
POST /classes/{class_id}/students

---

Case Study: Export large file

Problem:
- Timeout
- Blocking
- Out of memory
- Heavy computation

Solution: Async API

Step 1:
GET /products/jobs/export

Step 2:
GET /jobs/{job_id}

Step 3:
GET /jobs/{job_id}/result

---

Polling vs Callback:

Polling:
- Easy
- Waste resource

Callback:
- Efficient
- Complex

---

Idempotency:

Problem:
- Duplicate request

Solution:
Header:
Idempotency-Key: abc123

Server check unique in DB

---

API Documentation:

- Clear request format
- Clear response format
- All error cases
- cURL examples

---

Recap:

- Scalable
- Consistency
- Inspect everything
- Trade-offs

---

Homework:

Airline Booking APIs:
- Search flights
- Book flight
- Get booking history