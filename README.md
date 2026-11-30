# AI Baby Insights and Parenting Assistant

A mobile application that helps parents understand why their baby is crying and supports the child's care and early development from birth to 5 years.

> Final Year Project (FYP), BS Software Engineering, University of Central Punjab (UCP), Faculty of Information Technology and Computer Science.

## Project Status

| Item | Status |
|---|---|
| Current phase | Phase 1: Software Requirements Specification (SRS) |
| Methodology | Agile / Scrum (2-week sprints) |
| Planning | 11 epics, 32 backlog items, 32 user stories, 32 use cases |

## Key Features

- **Cry analysis:** record a 3-5 second cry; the app predicts the likely reason (hunger, sleepiness, discomfort, diaper change, general distress) with a confidence score. Results below 70% confidence ask the parent to re-record.
- **Care tracking:** log feeding, sleep and diaper changes and view a daily timeline.
- **Behavior quiz:** a rule-based questionnaire for silent or inactive babies.
- **Soothing sounds:** a sound library and suggestions based on the predicted cry reason.
- **Smart alerts and reminders:** feeding and sleep reminders, abnormal pattern alerts, vaccination reminders.
- **Analytics and milestones:** charts, insights and growth tracking against WHO growth charts.
- **Child development:** speech practice, physical activity challenges, learning and memory games, with points, badges and streaks.
- **Urdu and English** support, with optional voice commands and image/video input.

## Tech Stack

| Layer | Technology |
|---|---|
| Mobile app | React Native (Expo) |
| Backend API | Node.js, Express |
| ML service | Python (Flask / FastAPI), Librosa (MFCC features), CNN / Random Forest / SVM |
| Database and cloud | MongoDB, Firebase (Cloud Messaging, Storage) |
| Security | JWT, bcrypt |
| Design | Figma |
| Testing and CI | Jest, Supertest, PyTest, GitHub Actions |
| Project management | GitHub Projects (Kanban), Issues and Milestones |

## Repository Structure

```
docs/
  srs/            SRS documents
  proposal/       Approved project proposal
  use-cases/      Use case diagrams and PlantUML sources
  backlog/        Product backlog, user stories, sprint plan
design/           Figma links and exported screens
.github/          Issue templates, pull request template, CI workflows
mobile/           React Native (Expo) app          (from Sprint 1)
backend/          Node.js / Express API            (from Sprint 1)
ml-service/       Python ML service                (from Sprint 3)
```

## Team

| Name | Responsibility |
|---|---|
| Kinzul Iman | Group leader, Scrum Master |
| Zaira Imtiaz | Team member |
| Haseeb Yousaf | Team member |
| Shabbar Ali Shah | Team member |

**Advisor / Supervisor:** Zain Asghar
**Group ID:** [to be added]

## Workflow

- `main` is protected and only receives pull requests. `develop` is used for integration.
- Work happens on `feature/<short-name>` branches, one per user story or task.
- Commit messages follow `type: short description`, for example `docs: add use case diagrams`.
- Every pull request needs one review before merging.
- Tasks are tracked on the GitHub Projects Kanban board (To Do, In Progress, Testing, Done).

## Disclaimer

The app gives informational guidance only. It is not a medical device and does not diagnose. Parents should consult a doctor for any health concern.
