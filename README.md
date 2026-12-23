# Resume Analyzer

A Spring Boot web app where recruiters post jobs and candidates apply with a PDF resume. Google Gemini scores each resume against the job description and lists the missing skills.

## Tech stack

Java 25, Spring Boot 3.5, Spring Data JPA, PostgreSQL, Apache PDFBox and the Gemini API.

## Run it

1. Install JDK 25 and PostgreSQL, then create the database:

   ```sql
   CREATE DATABASE resume_db;
   ```

   The app connects to `localhost:5432` as the user `postgres`. Tables are created on first start.

2. Set two environment variables:

   | Variable | Value |
   |---|---|
   | `DB_PASSWORD` | Your PostgreSQL password |
   | `GOOGLE_AI_API_KEY` | A Gemini API key from Google AI Studio |

3. Start the app and open http://localhost:8080:

   ```bash
   sh mvnw spring-boot:run     # on Windows: mvnw.cmd spring-boot:run
   ```

## API

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create a `CANDIDATE` or `RECRUITER` account |
| POST | `/api/auth/login` | Log in |
| POST | `/api/jobs/post/{recruiterId}` | Post a job |
| GET | `/api/jobs/all` | List jobs |
| GET | `/api/jobs/{jobId}/candidates` | List applicants, best match first |
| POST | `/api/resume/upload/{userId}` | Upload a PDF resume |
| POST | `/api/resume/apply/{jobId}/{resumeId}` | Apply and get the match report |

## Known limits

This is a course project and is not ready for real users. Passwords are stored as plain text, and the API does not check who is calling it.
