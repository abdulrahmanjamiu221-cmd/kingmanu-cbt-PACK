# Database Schema

Tables: users, roles, subjects, exam_types, topics, questions, answer_options, explanations, exam_sessions, student_answers, results, bookmarks, study_checklists, checklist_activities, student_progress, notifications, admin_logs.

## users
id UUID PK, name TEXT, email CITEXT UNIQUE, password_hash TEXT, role TEXT (student|admin), target_exam TEXT, created_at TIMESTAMPTZ

## subjects
id UUID PK, name TEXT UNIQUE, exam_type TEXT, code TEXT

## topics
id UUID PK, subject_id FK -> subjects, name TEXT, UNIQUE(subject_id, name)

## questions
id UUID PK, exam_type TEXT, subject_id FK, topic_id FK, difficulty TEXT (Easy|Medium|Hard), question TEXT, explanation TEXT, source_type TEXT (Practice - Original | Verified Past), year INT NULL, image_url TEXT NULL, status TEXT (draft|reviewed|published), created_at TIMESTAMPTZ
Indexes: (subject_id, topic_id), (exam_type, difficulty), full-text on question.

## answer_options
id UUID PK, question_id FK, position INT (0-3), option_text TEXT, is_correct BOOLEAN

## exam_sessions
id UUID PK, user_id FK, exam_type TEXT, mode TEXT, subjects JSONB, started_at TIMESTAMPTZ, ends_at TIMESTAMPTZ, submitted_at TIMESTAMPTZ NULL, status TEXT

## student_answers
id UUID PK, session_id FK, question_id FK, selected_index INT NULL, flagged BOOLEAN, answered_at TIMESTAMPTZ, UNIQUE(session_id, question_id)

## results
id UUID PK, session_id FK UNIQUE, total INT, correct INT, incorrect INT, unanswered INT, score_percent NUMERIC, jamb_score_400 INT NULL, time_used_seconds INT, breakdown JSONB

## bookmarks, study_checklists, checklist_activities, student_progress, notifications, admin_logs
See API.md for fields. Admin logs record actor_id, action, entity, entity_id, created_at for every admin write.

Migrations: create tables in dependency order above. Seed: subjects + topics + sample questions from public/sample-questions.json.
