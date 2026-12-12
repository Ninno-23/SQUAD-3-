SQUAD 3 REPORTER — COMPLETE PACKAGE

CONTENTS
- SQUAD_3_REPORTER_COMPLETE.html : complete responsive exhibition and admin interface
- supabase_setup.sql              : new database schema, security policies, bucket, and legacy migration
- README_SETUP.txt                : setup instructions

WHAT CHANGED
- Reporters load dynamically from Supabase; there is no 11-person hard-coded limit.
- Each reporter can own multiple projects.
- Admin login uses Supabase Authentication plus an explicit squad3_admins allowlist.
- RLS protects reporter/project writes. The browser never receives a service-role key.
- Admin can add, edit, archive, restore, and delete reporters and projects.
- File replacement uploads the new object and saves the record before attempting to remove the old object.
- File type and 50 MB size checks are applied in the interface; storage also has a 50 MB cap and MIME allowlist (including text/html for the supplied portfolio). Older bucket-specific policies that mention reporter-files are removed before the new restricted policies are installed.
- HTML uploads are sandboxed in an opaque-origin iframe with no top-navigation permission. PDF and image previews use a sandboxed iframe; the Trazona HTML portfolio is previewed in a stricter opaque-origin sandbox; Office files can be opened/downloaded.
- The cinematic animations and responsive public exhibition are retained.
- If database setup is incomplete, the site falls back to a read-only preview instead of exposing local write controls. It caches the last successfully loaded exhibition metadata for read-only offline viewing.

SETUP — REQUIRED BEFORE SHARED ADMIN FEATURES WORK
1. Open your Supabase project dashboard for the project already configured in the HTML.
2. Go to SQL Editor, create a new query, paste/run the complete contents of supabase_setup.sql.
   This creates squad3_reporters, squad3_projects, squad3_admins, the RLS policies, and reporter-files bucket.
   It also seeds the existing eleven reporter names and attempts to migrate rows/files from the old reporter_infographics table.
3. Go to Authentication -> Users and create/invite the administrator account you will use.
   Do not add a public sign-up form to this exhibition.
4. Return to SQL Editor and run this statement, replacing the email with the exact admin email you created:

   insert into public.squad3_admins (user_id, email)
   select id, email
   from auth.users
   where lower(email) = lower('YOUR_ADMIN_EMAIL@example.com')
   on conflict (user_id) do nothing;

5. Host/open SQUAD_3_REPORTER_COMPLETE.html with an internet connection. The page uses the Supabase JS library from jsDelivr and the existing project URL/publishable key.
6. Click Admin Login, sign in with the allowlisted account, then use Manage reporters / Manage projects.

IMPORTANT NOTES
- I preserved the Supabase URL and publishable key already present in the supplied HTML. A Supabase publishable key is designed for browser use; the database and storage policies are what restrict write access. Never replace it with a secret/service-role key.
- I cannot run SQL inside your Supabase account from this workspace. You must run supabase_setup.sql and create/allowlist the administrator as described above. Until then, public viewing runs in read-only preview mode and admin login is disabled.
- The six original project files have been included in the ZIP under legacy_assets/. The SQL creates six project placeholders for the original reporter/project mapping when no cloud project has already been migrated. The six placeholders can display their matching files directly from legacy_assets/ as soon as you host the full extracted package (keep that folder beside the HTML file). You may optionally edit each placeholder in the admin dashboard and upload its matching file to Supabase Storage so it is cloud-backed. If the old reporter_infographics table already contains file_path values, those cloud projects are migrated automatically.
- Keep the entire extracted package structure when hosting: SQUAD_3_REPORTER_COMPLETE.html and the legacy_assets/ folder must remain side by side. The six original works display from that folder until you optionally upload them to cloud storage. The Storage bucket is public for reading because these are public exhibition documents. Upload/update/delete are restricted by the SQL policies to allowlisted administrators. Do not upload private documents.
- HTML project uploads are permitted for the supplied Trazona portfolio, but the viewer uses an opaque sandbox origin, allows scripts only inside that sandbox, and blocks top-level navigation and access to the exhibition page's DOM/storage. Only upload HTML presentations you trust.
- Back up your Supabase database and storage bucket before running the migration on a live project. The SQL script is designed to be re-runnable, but a backup is still recommended.

TROUBLESHOOTING
- “Read-only preview”: run the SQL script, check the Supabase project status, and reload the page.
- Login says not authorized: add the exact authenticated email to squad3_admins using the SQL statement above.
- Upload rejected: confirm file type, file size <= 50 MB, and that the reporter-files bucket was created.
- Permission denied: verify RLS policies and ensure the signed-in user has a row in squad3_admins.
- Existing remote files missing after migration: check that the old file_path objects are still present in Storage and that the bucket is named reporter-files.
