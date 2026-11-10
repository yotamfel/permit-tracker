# CLAUDE.md – Permit Tracker (SlotScout)

## מה הפרויקט
אתר שעוקב אחרי היתרים, מכסות, הגרלות וכרטיסים שנגמרים מהר בטרקים, פארקים לאומיים, קמפינג, צלילה וספארי בכל העולם (myslotscout.com).
מיועד למטיילים: עיון ביעדים בחינם, פתיחת פרטים מלאים (checklist, תאריכים מדויקים, התראות) בתשלום חד-פעמי לכל יעד, ומייל לפני שחלון ההזמנה נפתח.

## סטאק טכנולוגי
- **Backend:** Python + FastAPI + SQLAlchemy 2.0 + Alembic, Pydantic v2, auth עם JWT מותאם וגם Google Sign-In
- **DB:** PostgreSQL ב-Neon. **אין staging**: ה-`.env` מצביע ישר על פרודקשן
- **Frontend:** React 18 + Vite + Tailwind CSS + react-router v7 + react-i18next + react-helmet-async (SEO)
- **תשלומים:** Paddle (ב-README עדיין כתוב Stripe, אבל זה לא עדכני. הקוד משתמש ב-`paddle_service.py`)
- **מייל:** Resend · **ניטור:** Sentry (אופציונלי) · **Analytics:** GA4, נטען רק אחרי הסכמה לעוגיות
- **Hosting:** Vercel ל-frontend (`frontend/vercel.json`, `middleware.js`), Railway ל-API (`backend/Procfile`) ול-cron jobs
- **`git push` ל-`master` עולה לפרודקשן אוטומטית** (Vercel + Railway)

## מבנה תיקיות
- `backend/app/main.py`: יצירת ה-FastAPI app, CORS, security headers, רישום routers
- `backend/app/api/`: routes לפי תחום (destinations, auth, checkout, webhooks, admin, watchlist...)
- `backend/app/models/`: מודלי SQLAlchemy, קובץ לכל טבלה. `mixins.py` מכיל `UUIDPKMixin`/`TimestampMixin`, `enums.py` מכיל את ה-enums
- `backend/app/schemas/`: סכמות Pydantic. `mechanism_config.py` מאמת את ה-config לפי סוג המנגנון
- `backend/app/services/`: לוגיקה עסקית (paddle, email, release_date, i18n, ownership...)
- `backend/app/jobs/`: סקריפטים שרצים עם `python -m`: seed, imports, ו-cron jobs (`monitor_destinations`, `dispatch_*`)
- `backend/app/core/`: `config.py` (Settings), `deps.py` (get_db/get_current_user), `security.py`, `rate_limit.py`
- `backend/alembic/versions/`: מיגרציות (כ-38)
- `backend/tests/`: pytest (`test_purchase_cycle.py`, `test_release_date.py`)
- `frontend/src/pages/`: עמוד לכל route. `components/`: רכיבים משותפים. `lib/`: api client, contexts, analytics, עזרים
- `frontend/src/data/guides.js`: תוכן מאמרי ה-guides · `frontend/src/locales/en/`: מחרוזות UI
- `docs/`: `PROJECT_SPEC.md`, מקור האמת לשאלות scope · `future-i18n/`: תרגומים שהוקפאו (לא למחוק)
- `.claude/agents/`: סוכנים ייעודיים (researcher, reviewer, visitor-tester, ux-reviewer, marketing-seo)

## פקודות
Backend (מתוך `backend/`; אצל המשתמש זה Windows, `venv\Scripts\python.exe`):
- התקנה: `pip install -r requirements-dev.txt`
- הרצה: `python -m uvicorn app.main:app --reload` (OpenAPI ב-`/docs`)
- מיגרציות: `python -m alembic upgrade head` · יצירה: `python -m alembic revision --autogenerate -m "..."`
- בדיקות: `python -m pytest`
- Seed/admin: `python -m app.jobs.seed`, `python -m app.jobs.create_admin <email> <password>`

Frontend (מתוך `frontend/`): `npm install`, `npm run dev` (פורט 5173), `npm run build`, `npm run preview`
- **Lint/format:** לא מוגדר בפרויקט (אין eslint, ruff או prettier)

## משתני סביבה
Backend (`backend/.env.example`):
- `DATABASE_URL`: חיבור ל-Postgres (`postgresql+psycopg://...`) · `JWT_SECRET`: חתימת טוקנים
- `PADDLE_API_KEY` / `PADDLE_WEBHOOK_SECRET` / `PADDLE_PRICE_ID` / `PADDLE_API_BASE_URL`: תשלומים (sandbox או live)
- `EMAIL_PROVIDER_API_KEY` / `EMAIL_FROM`: שליחת מיילים דרך Resend
- `FRONTEND_URL` (גם CORS) / `BACKEND_URL`: לינקים מוחלטים · `GOOGLE_CLIENT_ID`: אימות Google ID token
- `SENTRY_DSN` / `ENVIRONMENT`: ניטור שגיאות (אופציונלי)

Frontend (`frontend/.env.example`):
- `VITE_API_URL`: כתובת ה-API · `VITE_GOOGLE_CLIENT_ID`: כפתור Google
- `VITE_PADDLE_CLIENT_TOKEN` / `VITE_PADDLE_ENVIRONMENT`: Paddle.js בצד הלקוח · `VITE_GA_MEASUREMENT_ID`: GA4 (אופציונלי)

## קונבנציות
- Python: type hints מלאים, `Mapped[...]`/`mapped_column`, PK מסוג UUID, timestamps דרך mixins
- Routes: `APIRouter(prefix="/api", tags=[...])`, DI עם `Depends(get_db)`/`get_current_user`, שגיאות עם `HTTPException(status.HTTP_..., "msg")`
- לוגיקה עסקית יושבת ב-`services/`, לא ב-routes. כתיבה ל-DB מתוך סקריפטים עוברת דרך `SessionLocal` והמודלים, לא raw SQL
- הערות בקוד מסבירות "למה" בהרחבה. לשמור על הסגנון הזה
- React: קומפוננטות פונקציונליות `.jsx`, PascalCase לקבצי קומפוננטות, camelCase ל-`lib/`
- Tailwind בלבד, עם תמיכה ב-dark mode (`dark:`) ופלטת `stone`. מחרוזות UI עוברות דרך `t()` של i18next
- התוכן כרגע באנגלית בלבד (i18n הוקפא לבקשת המשתמש, ראה README)

## כללים
אסור בלי לשאול קודם:
- כל כתיבה או מחיקה ב-DB (זה פרודקשן), ובמיוחד שינוי `is_published` של יעדים
- push ל-`master` (עולה לפרודקשן), מיגרציות שמוחקות או משנות עמודות קיימות
- תמחור, תשלומים/webhooks (Paddle), auth, דפים משפטיים (Terms/Privacy), טעינת GA או עוגיות
- מחיקת `future-i18n/`, שינוי `docs/PROJECT_SPEC.md`, שינוי כתובות ב-`vercel.json`/`middleware.js`
- פרסום או שליחה של תוכן בשם המשתמש בפלטפורמה חיצונית

לפני שמסיימים משימה:
- Backend: `python -m pytest` עובר. אם השתנה מודל, נוצרה מיגרציה מתאימה
- Frontend: `npm run build` עובר בלי שגיאות
- אין סודות או ערכי `.env` בקוד או ב-commit
- מספרים או עובדות בתוכן נבדקו מול נתונים חיים
- דיווח למשתמש בעברית
