# Birthday Club 12 — public form + private admin list

## 1. Create the database
Create a Supabase project, open SQL Editor, and run `schema.sql`.

## 2. Create your admin account
In Supabase Dashboard → Authentication → Users, create your own email/password user.

## 3. Add your Supabase connection
Open `index.html` and `admin.html`. Replace:
- `PASTE_YOUR_SUPABASE_URL`
- `PASTE_YOUR_SUPABASE_PUBLISHABLE_KEY`

Use the project's publishable/anon browser key, NOT a service-role/secret key.

## 4. Test
Open `index.html`, submit a test birthday, then open `admin.html` and sign in.

## 5. Put it online
GitHub Pages can host these static files. Push the project to a repository and enable Pages. Your public form is `index.html`; your private dashboard is `admin.html`.

Important privacy note:
The public page explicitly tells visitors that their name and date of birth are stored. Do not collect information without their knowledge.
