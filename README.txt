LITTLE MINDS — FIRST CONNECTED WEB APP

Files:
- index.html: bilingual parent sign-in, child profiles, game catalog and question runner.
- config.example.js: safe configuration template. Copy to config.js and fill in the Supabase Project URL and publishable/anon key.

IMPORTANT:
- Never use the Supabase service_role key in a browser app.
- Existing Supabase RLS policies and submit_game_answer RPC are relied upon.
- Parent email/password authentication is used. If email confirmation is enabled in Supabase, confirm the parent email before signing in.
- This is an initial MVP, not production-ready for children or paid subscriptions. Add consent, privacy/deletion workflows, security review, testing and legal review before public launch.

To test locally, open index.html from a simple static web server after creating config.js. A static hosting service can be used later; hosting availability and free-tier limits vary.
