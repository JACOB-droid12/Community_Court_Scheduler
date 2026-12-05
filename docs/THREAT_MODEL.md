# Threat model

## Scope and assets

The barangay basketball court scheduler uses a React/Vite frontend, an Express server, and MariaDB/MySQL for offline Windows operation. Protected assets include the reservation ledger, resident full_name, contact_no and address fields, staff and administrator password hashes, activity_logs, the local .env file, and database backups.

## Trust boundaries

- The browser on an office workstation sends requests to Express.
- Public routes include /health, /login and static assets. Core operations require a signed-in session, and administrative operations require the ADMIN role. The barangay_scheduler_sid cookie uses httpOnly and sameSite set to lax in src/app.js. Authentication and session checks live under src/features/users.
- Express connects to the database pool configured in src/config/database.js.
- Windows filesystem permissions govern access to .env, the MariaDB data directory, and backups.

## Threats and controls

- **SQL injection.** Application repositories use mysql2/promise execute() with namedPlaceholders enabled. Dynamic WHERE clauses assemble fixed predicates with bound values. Run npm run verify:sql for static SQL checks.
- **Account and session compromise.** bcryptjs hashes passwords. getRequiredSessionSecret() in src/config/sessionSecret.js enforces a minimum of 32 characters and rejects known placeholders. Rotate the seeded admin password before office use. Before serving beyond localhost, add session ID regeneration on login, login rate limiting, and CSRF tokens. Serve office LAN traffic over TLS and enable cookie.secure.
- **Unauthorized changes.** requireSignedIn guards core routes. User management uses requireAdmin and prevents self-deactivation. Administrative role checks also protect court policy and Clear-for-Public-Use. The activity_logs table records logins, logouts, and reservation mutations.
- **Invalid input and double bookings.** userValidation.js and reservationValidation.js validate requests before persistence. Reservation create and update use transactions with the MariaDB GET_LOCK(:lockName, 10) advisory lock to serialize conflicting work.
- **Excessive database access.** The portable configuration defaults to root. Provision an office runtime account with SELECT, INSERT, UPDATE, DELETE, and LOCK TABLES on barangay_court_scheduler and a strong random DB_PASSWORD in the gitignored .env. Use separate credentials for schema setup and restrict access to backups and database files.
- **Error leakage.** Route error handlers show raw database error details only when NODE_ENV is development.
