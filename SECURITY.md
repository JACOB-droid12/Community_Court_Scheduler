# Security policy

Security fixes apply to the main branch and the current offline Windows release.

Report vulnerabilities privately through the repository's Security tab using GitHub Security Advisories. Please keep security disclosures out of public issues. Include the affected release and impact, with resident data and credentials redacted. We aim to acknowledge reports within 72 hours.

The scheduler is designed for offline-first Windows deployment. It requires an APP_SESSION_SECRET of at least 32 characters and rejects known public placeholders. Passwords are hashed with bcryptjs. Database access uses mysql2/promise parameterized queries with namedPlaceholders enabled. The application enforces separate ADMIN and staff permissions.

Rotate the seeded administrator password before office deployment. See [the threat model](docs/THREAT_MODEL.md) for deployment boundaries and remaining controls.
