# Task Manager Extended

A static JavaScript task manager that uses Supabase REST API to save tasks and categories.

**Student ID:** 73176

**Live Application:** https://vistula-team-project-73176.github.io/vistula-task-manager-extended/

**Statistics Page:**  https://vistula-team-project-73176.github.io/vistula-task-manager-extended/statistics.html

## Database

This project uses a separate Supabase demo project. The previous assignment’s database and task data remain unchanged.

The `categories` table has a generated BIGINT ID and required TEXT name. The `tasks` table has a generated BIGINT ID, required title, optional description, completed status (default false), and a required `category_id` foreign key to `categories.id`. Each task belongs to one category; a category can have many tasks.

Run `database.sql` in the new project to create the tables and RLS policies. The app uses the Supabase publishable key in `config.json`. Demo access is public, so do not store private information or use a service-role/secret key.

## REST API examples

Use the project URL and publishable key from the new Supabase project:

```text
GET /rest/v1/categories?select=*
GET /rest/v1/tasks?select=*,categories(name)
POST /rest/v1/categories
POST /rest/v1/tasks
GET /rest/v1/tasks?category_id=eq.<category-id>
GET /rest/v1/tasks?completed=eq.false
PATCH /rest/v1/tasks?id=eq.<real-task-id>
DELETE /rest/v1/tasks?id=eq.<real-task-id>
```
## Collaboration Pull Requests

- Partner’s merged PR adding `statistics.html` to this repository: https://github.com/vistula-team-project-73176/vistula-task-manager-extended/pull/1
- My merged PR adding the equivalent statistics page to my partner’s repository: https://github.com/vistula-team-project-73484/vistula-task-manager-extended/pull/1
