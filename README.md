# WeDigItPlus

A timekeeping app for soil-erosion and construction field crews that I built with Grok. It runs on my home server and works on a phone.

- **Different screens for each role.** Laborers, supervisors and admins each get their own home screen. Laborers submit and edit their own entries. Supervisors approve work and manage job sites and tasks. Admins also manage users and can see a sign-in log.
- **Daily entries.** Each entry has tasks, lots, quantities and hours, and a photo can be attached to each task.
- **Approvals and reports.** Supervisors approve entries, deny them with a reason, or bulk-approve several at once. Weekly totals run Saturday to Friday, and reports export to CSV with filters for job site, laborer and status.
- **Admin controls.** Admins can deactivate and reactivate users and job sites, see each user's last login, and review sign-in history.
- **Built to run anywhere.** It's a mobile-friendly Bootstrap 5 interface packaged as a Docker image, and it runs on Unraid behind a reverse proxy.

These screenshots use made-up demo data only. The app itself is private.

## Laborer dashboard

![Laborer dashboard](images/laborer-dashboard.svg)

## Supervisor approvals

![Supervisor approvals](images/supervisor-approvals.svg)

## Admin dashboard

![Admin dashboard](images/admin-dashboard.svg)
