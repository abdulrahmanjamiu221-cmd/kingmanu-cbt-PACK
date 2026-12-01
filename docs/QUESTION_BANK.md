# Question Bank — How to Reach 20,000 (Honestly)

Current build ships a seeded bank of real original practice questions. The count shown in the app is the TRUE count.

Do NOT:
- Duplicate questions to inflate the count.
- Label generated practice questions as official JAMB/WAEC/NECO past questions.

Do:
- Import licensed / public-domain / authorised / original questions via Admin → Import.
- Tag each question: sourceType = 'Practice - Original' or 'Verified Past' (only with proof of licence/verification).
- Every question needs: question text, 4 options, correctIndex, subject, topic, difficulty, explanation.

Import formats: JSON array or CSV — see public/sample-questions.json for an example. The importer validates, skips duplicates (same normalised question text + subject), and reports imported / skipped / errors.

Target distribution (example for 20,000): JAMB 12,000, WAEC 4,500, NECO 3,500 — spread across all subjects, topics and difficulties. Track it in Admin → Question Bank → Distribution.
