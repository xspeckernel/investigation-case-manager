# Investigation Case Manager

Case management system for OSINT investigations.

## Features

- **Case Management** - Create, update, list, close cases with status/priority
- **Evidence Tracking** - Files, URLs, screenshots, notes with hashes
- **Task Management** - Assignable tasks with due dates and priorities
- **Notes & Timeline** - Collaborative notes with full audit trail
- **Export** - JSON, Markdown, HTML reports
- **SQLite Storage** - Local database, no external dependencies

## Installation

```bash
npm install -g investigation-case-manager
```

Or from source:

```bash
git clone https://github.com/username/investigation-case-manager
cd investigation-case-manager
npm install
npm run build
```

## Usage

```bash
# Create case
case-manager create "Phishing Investigation" --priority high --assignee analyst1

# List cases
case-manager list --status open

# Add evidence
case-manager evidence add <case-id> --type file --path ./screenshot.png --title "Phishing page"

# Add task
case-manager task add <case-id> --title "Analyze headers" --priority high

# Add note
case-manager note add <case-id> --author analyst1 --content "Found suspicious domain"

# View timeline
case-manager timeline <case-id>

# Export report
case-manager export <case-id> --format markdown --output report.md
```

## License

MIT
