# Digital Prabhag 03

Responsive citizen-services portal for Prabhag No. 03.

## Stack
- Public website: static HTML/CSS/JavaScript on Vercel.
- API: Cloudflare Worker `digital-prabhag-03-api`.
- Database: Cloudflare D1 `digital-prabhag-03`.
- Admin: `/admin.html`, protected by a Cloudflare Worker secret (`ADMIN_KEY`).

## Implemented
- Complaint submission with generated reference ID.
- Public complaint tracking by reference ID (does not expose mobile or complaint description).
- Admin dashboard with counts and recent complaints.
- Admin complaint status updates and public progress timeline.
- Admin publishing for camps, development projects and notices.
- Public display of published camps, projects and notices.
- API health endpoint.

## API
- `GET /api/health`
- `GET /api/camps`, `GET /api/projects`, `GET /api/notices`
- `POST /api/complaints`
- `GET /api/complaints/:id`
- Admin endpoints require `X-Admin-Key`: `GET /api/admin/overview`, `PATCH /api/admin/complaints/:id`, `POST /api/admin/camps`, `POST /api/admin/projects`, `POST /api/admin/notices`.

## Not yet implemented
Camp registration, volunteer/blood-donor workflows, R2 document/photo upload, SMS/WhatsApp notifications, role-specific officer accounts, full audit/report exports, and verified government scheme content. These must not be represented as operational until implemented and tested.

## Privacy and accuracy
- Complaint mobile numbers and descriptions are stored privately and excluded from public tracking responses.
- Never collect Aadhaar numbers or medical details unless strictly necessary and legally reviewed.
- Do not invent government affiliation, ward boundaries, budgets, eligibility, contact details or project status. Publish verified records with source and update date.
- Configure and rotate the admin secret securely; never commit it to Git.
