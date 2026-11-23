# GitHub-first deployment workflow — Homesake

The public website's Netlify production branch remains GitHub `main`. Stage all non-urgent website, portal, and mobile-facing code changes in `staging` first.

- Make and review related edits together on `staging`.
- Test role-specific login, admin/technician/client privacy boundaries, Supabase permissions, and checklist flows before publication.
- Create a pull request from `staging` to `main` and merge one reviewed batch when ready for production; avoid repeated small production deploys.
- Preserve existing Netlify site, DNS, domain, environment variables and HTTPS settings.
- Do not use Netlify Agent Runners for routine edits. Avoid unneeded deployment previews, excessive image bandwidth, and repeated rebuilds.
- Review Netlify team credit usage periodically. If site is suspended, do not run retry loops that consume resources.
- Note: `staging` is a convention rather than enforced branch protection; production remains on `main`.
