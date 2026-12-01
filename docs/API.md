# API Spec (Future Backend — Node + Express + Postgres)

Base: /api/v1

Auth: POST /auth/register, POST /auth/login, POST /auth/forgot-password, POST /auth/reset-password. JWT Bearer. bcrypt hashing. Rate limit: 100 req / 15 min per IP on auth.

Questions: GET /questions?examType=&subject=&topic=&difficulty=&page=&limit= (never returns correct answer before submission — returns options shuffled, correct hidden), POST /admin/questions, PUT /admin/questions/:id, DELETE /admin/questions/:id, POST /admin/questions/import (JSON/CSV, validates 4 options + correct + subject), GET /admin/questions/export.

Exams: POST /exams (create session, server sets ends_at), GET /exams/:id, POST /exams/:id/answers (auto-save), POST /exams/:id/submit (server-authoritative timing, computes result).

Dashboard: GET /dashboard/summary, GET /results, GET /results/:id
Checklist: GET /checklist, PUT /checklist/:id, POST /checklist/tasks
Admin: GET /admin/overview, GET /admin/users, GET /admin/audit-logs, POST /admin/announcements

Security: input validation, parameterised queries (no SQL injection), RBAC middleware, audit logging, pagination everywhere, indexes on questions(subject,topic) and answers(session,question).
