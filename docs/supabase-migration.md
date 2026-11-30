# Supabase database migration workflow

## Target project
The dedicated NAMMA NAGARA Supabase project is `bslblmfthuzgywhltasx`. The Express API continues to connect server-side using `pg`; the browser does not access Supabase Data API directly.

## Applied cloud migrations
The following migrations have already been applied to the target project. Their filenames preserve the recorded Supabase migration versions:

1. `20261130190804_namma_nagara_initial_schema.sql`
2. `20261130190811_namma_nagara_rls_hardening.sql`
3. `20261130190824_namma_nagara_function_hardening.sql`

The initial schema creates the 25 application tables, PostGIS spatial columns/indexes, enum types, constraints, sequences, and trigger functions/triggers. PostGIS and pgcrypto were already enabled in the target project; the baseline SQL also uses `CREATE EXTENSION IF NOT EXISTS`.

The security migration enables RLS on all 25 application tables and revokes direct table, sequence, and function access from Supabase `anon` and `authenticated` roles. This matches the current server-only access model: Express enforces authentication, roles, and record ownership. Do not add broad Data API policies unless the architecture is deliberately changed and reviewed.

The function-hardening migration restricts execution of the automatic RLS helper event-trigger function and pins safe search paths on application trigger functions.

## GitHub deployment
Supabase GitHub integration expects migration files under `supabase/migrations/`. Keep all future database changes as new, timestamped SQL migration files committed to the connected repository. Do not edit production schema directly in the dashboard once migration-based deployment is enabled.

The SQL files committed here mirror migrations already applied through the Supabase management connection. When linking this repository to Supabase, confirm the project reference and migration history before enabling automatic production deployment. Do not replay the initial schema on an already initialized database.

## Application configuration and secrets
- Set the Supabase session-pooler connection string in `server/.env` as `DATABASE_URL` and set `DB_SSL=true`.
- Never commit `.env`, database passwords, Supabase service-role/secret keys, OAuth credentials, or uploaded images.
- The API currently stores complaint photos using protected local storage. Supabase Storage integration is a separate future task; keep any eventual bucket private and access it only through the server.
