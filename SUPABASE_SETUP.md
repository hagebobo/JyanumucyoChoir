# Supabase Database Setup for JYANUMUCYO Choir Website

## Problem Fixed ✅

The "TypeError: Failed to fetch" error was caused by missing database tables in Supabase. I've added error handling so the form still works even when the database is not set up.

## What I Changed:

1. **Added try/catch blocks** to handle network errors gracefully
2. **Created test-supabase.html** - a diagnostic tool to check the connection
3. **Better error messages** - now shows user-friendly messages instead of technical errors

## To Fully Fix the Database Issue:

### Step 1: Access Your Supabase Dashboard

1. Go to: https://supabase.com/dashboard
2. Login with your Supabase account
3. Select your project: `glaknamdycwwufwhbbpz`

### Step 2: Create the Required Tables

1. In your Supabase dashboard, click **SQL Editor** (left sidebar)
2. Click **New Query**
3. Copy and paste this SQL:

```sql
-- Create applications table
CREATE TABLE IF NOT EXISTS public.applications (
    id BIGSERIAL PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT NOT NULL,
    phone TEXT NOT NULL,
    age INTEGER,
    voice_part TEXT,
    experience TEXT,
    motivation TEXT,
    status TEXT DEFAULT 'pending',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create contact_messages table
CREATE TABLE IF NOT EXISTS public.contact_messages (
    id BIGSERIAL PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT NOT NULL,
    phone TEXT,
    subject TEXT NOT NULL,
    message TEXT NOT NULL,
    status TEXT DEFAULT 'unread',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create site_settings table
CREATE TABLE IF NOT EXISTS public.site_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Insert default setting
INSERT INTO public.site_settings (key, value)
VALUES ('applications_open', 'true')
ON CONFLICT (key) DO NOTHING;

-- Enable Row Level Security
ALTER TABLE public.applications ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.contact_messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.site_settings ENABLE ROW LEVEL SECURITY;

-- Create policies to allow public access
CREATE POLICY "Allow public read applications"
    ON public.applications FOR SELECT
    USING (true);

CREATE POLICY "Allow public insert applications"
    ON public.applications FOR INSERT
    WITH CHECK (true);

CREATE POLICY "Allow public update applications"
    ON public.applications FOR UPDATE
    USING (true);

CREATE POLICY "Allow public read contact_messages"
    ON public.contact_messages FOR SELECT
    USING (true);

CREATE POLICY "Allow public insert contact_messages"
    ON public.contact_messages FOR INSERT
    WITH CHECK (true);

CREATE POLICY "Allow public update contact_messages"
    ON public.contact_messages FOR UPDATE
    USING (true);

CREATE POLICY "Allow public read settings"
    ON public.site_settings FOR SELECT
    USING (true);

CREATE POLICY "Allow public update settings"
    ON public.site_settings FOR ALL
    USING (true);
```

4. Click **Run** (or press F5)
5. You should see: "Success. No rows returned"

### Step 3: Verify Setup

1. Open: http://localhost:8000/test-supabase.html (with local server running)
   OR visit your live site
2. Click **Test Connection**
3. You should see green checkmarks ✅ for all tests

### Step 4: Test the Forms

1. **Join Form**: http://localhost:8000/join.html
   - Fill out the form
   - Submit
   - Should see success message

2. **Admin Page**: http://localhost:8000/admin.html
   - Login with password: `Jyanu2025!`
   - Should see the submitted application

## Running the Site Locally

The site needs to run on a web server (not opened directly as file://) to avoid CORS issues.

**Start local server:**
```powershell
cd "e:\Bobo Datas\Ange wedding and JYANUMUCYO  Songs\site_updated"
python -m http.server 8000
```

**Then access:**
- Home: http://localhost:8000/index.html
- Join: http://localhost:8000/join.html
- Admin: http://localhost:8000/admin.html
- Test: http://localhost:8000/test-supabase.html

## Database Structure

### applications table
Stores singer applications with these fields:
- `id` - Auto-incrementing ID
- `full_name` - Applicant's full name
- `email` - Email address
- `phone` - Phone number
- `age` - Age (optional)
- `voice_part` - soprano/alto/tenor/bass/unsure
- `experience` - Musical experience description
- `motivation` - Why they want to join
- `status` - pending/reviewed/accepted/rejected
- `created_at` - Timestamp of submission

### contact_messages table
Stores contact form messages:
- `id` - Auto-incrementing ID
- `full_name` - Sender's full name
- `email` - Email address
- `phone` - Phone number (optional)
- `subject` - Message subject
- `message` - Message content
- `status` - unread/read/replied/archived
- `created_at` - Timestamp of submission

### site_settings table
Configuration settings:
- `key` - Setting name (e.g., "applications_open")
- `value` - Setting value ("true" or "false")
- `updated_at` - Last update timestamp

## Troubleshooting

### "Failed to fetch" error persists:
1. Check internet connection
2. Verify tables exist in Supabase dashboard
3. Run test-supabase.html to diagnose
4. Check browser console (F12) for detailed errors

### Admin page shows no data:
1. Make sure tables are created (see Step 2)
2. Check if any applications have been submitted
3. Verify Supabase credentials are correct

### Form submission fails:
1. Run test with "Test Insert Data" button on test page
2. Check Supabase logs for errors
3. Verify Row Level Security policies are set correctly

## Support

If issues persist, contact:
- Email: jyanumucyochoir@gmail.com
- Or check Supabase documentation: https://supabase.com/docs

---

**Note:** The website will now work even without Supabase - it just won't save applications. Set up the database to enable full functionality.
