# Search Queries for Job Scraper — Mahesh Manjrekar

## Search Sites

Primary (US job market):
- **linkedin.com/jobs** — LinkedIn (use linkedin-search skill)
- **indeed.com** — broad US job board
- **levels.fyi/jobs** — eng leadership roles at tech companies
- **builtin.com** — tech-focused job board

Secondary (company career pages via Google):
- Direct Google searches: `site:<company>.com/careers "[ROLE]"`

## Query Categories

### Priority 1: Engineering Leadership

Senior leadership with P&L, team-building, and cross-functional scope.

```
LinkedIn: "Director of Software Engineering" United States
LinkedIn: "Senior Engineering Manager" United States
LinkedIn: "VP of Engineering" United States
LinkedIn: "Head of Engineering" United States
```

### Priority 2: Senior / Staff Engineering Manager

Hands-on management, growing engineering orgs, technical strategy.

```
LinkedIn: "Engineering Manager" "staff" United States
LinkedIn: "Senior Engineering Manager" "platform" United States
LinkedIn: "Senior Engineering Manager" "product" United States
```

### Priority 3: Technical Program Management / Adjacent

Roles that blend delivery, org design, and engineering depth.

```
LinkedIn: "Director of Engineering" United States
LinkedIn: "Technical Program Manager" senior United States
LinkedIn: "Principal Engineering Manager" United States
```

### Priority 4: Broader Engineering / IC-to-Management Bridge

For roles where strong IC background transfers into leadership.

```
LinkedIn: "Staff Engineer" "leadership" United States
LinkedIn: "Engineering Lead" United States
```

## Location Filter

Acceptable job locations (remote-first preferred):
- **Remote** — strongly preferred
- **[YOUR_CITY], [YOUR_STATE]** — update with your city
- Open to hybrid if within reasonable distance

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed.

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2–3 custom queries for that focus. For example:
- `/scrape fintech` → Priority 1 + 2 queries narrowed to fintech companies
- `/scrape remote` → all categories with remote filter added
