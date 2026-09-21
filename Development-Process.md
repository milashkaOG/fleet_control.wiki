# Development Process

Разработка FleetControl управляется через Jira, Git и GitHub.

## Jira

Используемые типы работ:

- Epic
- Story
- Task
- Bug
- Subtask

Основной workflow:

```text
To Do
  ↓
In Progress
  ↓
In Review
  ↓
Testing
  ↓
Ready for Release
  ↓
Done

Если в ходе Code Review требуются изменения:

In Review → In Progress

После доработки используется тот же Pull Request.