# CivicConnect – Community Issue Reporting Platform

CivicConnect is a civic-focused web application concept designed to help residents report local issues, follow their progress, and participate in neighborhood activities. The project uses Hyderabad/Miyapur-oriented sample data to demonstrate the reporting-to-resolution workflow.

## Key Features

- Citizen-facing neighborhood dashboard
- Browse and submit civic issue reports
- Support reported issues and view progress
- Community activities and participation flows
- Authority workspace to review reports and update resolution status
- Issue priority and AI-confidence fields represented in the API contract

## Technology Stack

- **Language:** TypeScript
- **Runtime / API:** Node.js, Express 5
- **Database:** PostgreSQL with Drizzle ORM
- **Validation:** Zod
- **API contract / code generation:** OpenAPI and Orval
- **Workspace tooling:** pnpm

## Development Commands

Use the commands below from the repository root:

```bash
pnpm --filter @workspace/api-server run dev
pnpm run typecheck
pnpm run build
pnpm --filter @workspace/api-spec run codegen
```

For local database development, configure the `DATABASE_URL` environment variable and follow the database package instructions.

## Architecture Notes

- The first release is designed as a responsive web application for desktop and mobile browsers.
- AI-related classification is represented through confidence and priority fields; this does not by itself mean a live AI model is integrated.
- Issue photos are represented with an optional URL field in the initial API design.

## Project Documentation

See [main.md](main.md) for the detailed workspace commands, product workflow, architecture decisions, and development notes.

## Future Improvements

- Add end-to-end tests for citizen and authority workflows
- Integrate a production-ready authentication and authorization flow
- Add secure image upload and storage
- Connect a real issue-classification service if required

---
A software development project focused on civic technology and community workflows.
