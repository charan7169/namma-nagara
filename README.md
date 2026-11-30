# NAMMA NAGARA

Smart waste-management and collection-monitoring platform.

## Architecture
- React/Vite client
- Express API with PostgreSQL + PostGIS
- Supabase PostgreSQL used as the managed database; the application accesses it through the Express server using the server-side `pg` connection pool.
- Photos remain in the API's protected local storage until private Supabase Storage integration is implemented and tested.

## Database migrations
Database changes are tracked under `supabase/migrations/` and are applied in filename order. The initial schema and security migrations in this repository mirror the migrations already applied to the dedicated Supabase project.

Do not replay the initial schema against a database that already contains the NAMMA NAGARA tables. For an existing project, use Supabase's migration history and apply only migrations that are not yet recorded.

## Secrets
Never commit `.env` files, database passwords, Supabase service-role/secret keys, OAuth credentials, uploaded photos, or local build/dependency folders. Keep all database credentials server-side.
