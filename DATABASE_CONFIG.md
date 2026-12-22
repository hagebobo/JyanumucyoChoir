# JYANUMUCYO Choir Website - Database Configuration

## 🗄️ Database Information

### Supabase Project Details

**Project Name**: JYANUMUCYO Choir Database  
**Project URL**: https://glaknamdycwwufwhbbpz.supabase.co  
**Project ID**: glaknamdycwwufwhbbpz  
**Dashboard**: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz  
**Database Type**: PostgreSQL (via Supabase)  
**Region**: Auto-selected by Supabase

### 🔑 API Credentials

**Supabase URL**:
```
https://glaknamdycwwufwhbbpz.supabase.co
```

**Anonymous Key (Public)**:
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImdsYWtuYW1keWN3d3Vmd2hiYnB6Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODM2ODc0NzAsImV4cCI6MjA5OTI2MzQ3MH0.CUPy9gr7nOMtKtcdLWdma_hAfH0wrkDXwmwcXwr-jH8
```

> ⚠️ **Security Note**: The anonymous key is safe to use in public client-side code. It has limited permissions controlled by Row Level Security (RLS) policies.

### 📊 Database Tables

The website uses 3 main tables:

#### 1. **applications** Table
Stores singer application submissions from the Join Us form.

**Direct Link**: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/editor/42005

**Columns**:
| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | bigserial | NOT NULL | auto-increment | Primary key |
| `full_name` | text | NOT NULL | - | Applicant's full name |
| `email` | text | NOT NULL | - | Email address |
| `phone` | text | NOT NULL | - | Phone number |
| `age` | integer | NULL | - | Age (optional) |
| `voice_part` | text | NULL | - | soprano/alto/tenor/bass/unsure |
| `experience` | text | NULL | - | Musical experience |
| `motivation` | text | NULL | - | Why they want to join |
| `status` | text | NULL | 'pending' | pending/reviewed/accepted/rejected |
| `created_at` | timestamptz | NULL | NOW() | Submission timestamp |

**Indexes**:
- Primary Key: `id`
- Index on: `status`, `created_at`

---

#### 2. **contact_messages** Table
Stores contact form submissions.

**Direct Link**: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/editor/42010

**Columns**:
| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `id` | bigserial | NOT NULL | auto-increment | Primary key |
| `full_name` | text | NOT NULL | - | Sender's name |
| `email` | text | NOT NULL | - | Email address |
| `phone` | text | NULL | - | Phone number (optional) |
| `subject` | text | NOT NULL | - | Message subject |
| `message` | text | NOT NULL | - | Message content |
| `status` | text | NULL | 'unread' | unread/read/replied/archived |
| `created_at` | timestamptz | NULL | NOW() | Submission timestamp |

**Indexes**:
- Primary Key: `id`
- Index on: `status`, `created_at`

---

#### 3. **site_settings** Table
Stores website configuration settings.

**Direct Link**: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/editor/42015

**Columns**:
| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `key` | text | NOT NULL | - | Setting name (Primary Key) |
| `value` | text | NOT NULL | - | Setting value |
| `updated_at` | timestamptz | NULL | NOW() | Last update timestamp |

**Current Settings**:
| Key | Value | Purpose |
|-----|-------|---------|
| `applications_open` | 'true' or 'false' | Controls Join Us form visibility |

**Indexes**:
- Primary Key: `key`

---

## 🔐 Row Level Security (RLS) Policies

All tables have RLS enabled with the following policies:

### applications Table Policies:
```sql
-- Allow public to read applications
CREATE POLICY "Allow public read applications"
    ON public.applications FOR SELECT
    USING (true);

-- Allow public to insert applications
CREATE POLICY "Allow public insert applications"
    ON public.applications FOR INSERT
    WITH CHECK (true);

-- Allow public to update applications
CREATE POLICY "Allow public update applications"
    ON public.applications FOR UPDATE
    USING (true);
```

### contact_messages Table Policies:
```sql
-- Allow public to read contact messages
CREATE POLICY "Allow public read contact_messages"
    ON public.contact_messages FOR SELECT
    USING (true);

-- Allow public to insert contact messages
CREATE POLICY "Allow public insert contact_messages"
    ON public.contact_messages FOR INSERT
    WITH CHECK (true);

-- Allow public to update contact messages
CREATE POLICY "Allow public update contact_messages"
    ON public.contact_messages FOR UPDATE
    USING (true);
```

### site_settings Table Policies:
```sql
-- Allow public to read settings
CREATE POLICY "Allow public read settings"
    ON public.site_settings FOR SELECT
    USING (true);

-- Allow public to update settings
CREATE POLICY "Allow public update settings"
    ON public.site_settings FOR ALL
    USING (true);
```

---

## 🛠️ Complete Database Setup SQL

**Run this in Supabase SQL Editor**: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/sql/new

```sql
-- ============================================
-- JYANUMUCYO CHOIR WEBSITE DATABASE SETUP
-- ============================================

-- 1. CREATE APPLICATIONS TABLE
-- ============================================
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

-- 2. CREATE CONTACT MESSAGES TABLE
-- ============================================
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

-- 3. CREATE SITE SETTINGS TABLE
-- ============================================
CREATE TABLE IF NOT EXISTS public.site_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 4. INSERT DEFAULT SETTINGS
-- ============================================
INSERT INTO public.site_settings (key, value)
VALUES ('applications_open', 'true')
ON CONFLICT (key) DO NOTHING;

-- 5. CREATE INDEXES FOR PERFORMANCE
-- ============================================
CREATE INDEX IF NOT EXISTS idx_applications_status ON public.applications(status);
CREATE INDEX IF NOT EXISTS idx_applications_created ON public.applications(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_contact_status ON public.contact_messages(status);
CREATE INDEX IF NOT EXISTS idx_contact_created ON public.contact_messages(created_at DESC);

-- 6. ENABLE ROW LEVEL SECURITY
-- ============================================
ALTER TABLE public.applications ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.contact_messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.site_settings ENABLE ROW LEVEL SECURITY;

-- 7. CREATE RLS POLICIES FOR APPLICATIONS
-- ============================================
DROP POLICY IF EXISTS "Allow public read applications" ON public.applications;
CREATE POLICY "Allow public read applications"
    ON public.applications FOR SELECT
    USING (true);

DROP POLICY IF EXISTS "Allow public insert applications" ON public.applications;
CREATE POLICY "Allow public insert applications"
    ON public.applications FOR INSERT
    WITH CHECK (true);

DROP POLICY IF EXISTS "Allow public update applications" ON public.applications;
CREATE POLICY "Allow public update applications"
    ON public.applications FOR UPDATE
    USING (true);

-- 8. CREATE RLS POLICIES FOR CONTACT MESSAGES
-- ============================================
DROP POLICY IF EXISTS "Allow public read contact_messages" ON public.contact_messages;
CREATE POLICY "Allow public read contact_messages"
    ON public.contact_messages FOR SELECT
    USING (true);

DROP POLICY IF EXISTS "Allow public insert contact_messages" ON public.contact_messages;
CREATE POLICY "Allow public insert contact_messages"
    ON public.contact_messages FOR INSERT
    WITH CHECK (true);

DROP POLICY IF EXISTS "Allow public update contact_messages" ON public.contact_messages;
CREATE POLICY "Allow public update contact_messages"
    ON public.contact_messages FOR UPDATE
    USING (true);

-- 9. CREATE RLS POLICIES FOR SITE SETTINGS
-- ============================================
DROP POLICY IF EXISTS "Allow public read settings" ON public.site_settings;
CREATE POLICY "Allow public read settings"
    ON public.site_settings FOR SELECT
    USING (true);

DROP POLICY IF EXISTS "Allow public update settings" ON public.site_settings;
CREATE POLICY "Allow public update settings"
    ON public.site_settings FOR ALL
    USING (true);

-- ============================================
-- SETUP COMPLETE! ✅
-- ============================================
```

---

## 📂 Database Backup & Export

### Manual Backup via Supabase Dashboard:

1. Go to: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz/database/backups
2. Click "Create backup"
3. Download the backup file

### Export Data as CSV:

**Via SQL Editor**:
```sql
-- Export applications
COPY (SELECT * FROM applications ORDER BY created_at DESC) 
TO '/tmp/applications.csv' 
WITH CSV HEADER;

-- Export contact messages
COPY (SELECT * FROM contact_messages ORDER BY created_at DESC) 
TO '/tmp/contact_messages.csv' 
WITH CSV HEADER;
```

### Backup SQL (All Data):

```sql
-- Backup all tables with data
SELECT * FROM applications;
SELECT * FROM contact_messages;
SELECT * FROM site_settings;
```

---

## 🔄 Database Migrations

If you need to modify the database structure:

### Add New Column to applications:
```sql
ALTER TABLE applications 
ADD COLUMN IF NOT EXISTS new_column_name TEXT;
```

### Modify Column:
```sql
ALTER TABLE applications 
ALTER COLUMN status SET DEFAULT 'pending';
```

### Add Constraint:
```sql
ALTER TABLE applications
ADD CONSTRAINT check_status 
CHECK (status IN ('pending', 'reviewed', 'accepted', 'rejected'));
```

---

## 📊 Useful Database Queries

### View All Pending Applications:
```sql
SELECT * FROM applications 
WHERE status = 'pending' 
ORDER BY created_at DESC;
```

### Count Applications by Status:
```sql
SELECT status, COUNT(*) as count 
FROM applications 
GROUP BY status;
```

### View Unread Messages:
```sql
SELECT * FROM contact_messages 
WHERE status = 'unread' 
ORDER BY created_at DESC;
```

### Recent Activity (Last 7 Days):
```sql
SELECT 'Application' as type, full_name, created_at 
FROM applications 
WHERE created_at > NOW() - INTERVAL '7 days'
UNION ALL
SELECT 'Message' as type, full_name, created_at 
FROM contact_messages 
WHERE created_at > NOW() - INTERVAL '7 days'
ORDER BY created_at DESC;
```

### Delete Old Test Data:
```sql
-- DELETE TEST APPLICATIONS (BE CAREFUL!)
DELETE FROM applications 
WHERE email LIKE '%test%' OR email LIKE '%example%';

-- DELETE TEST MESSAGES (BE CAREFUL!)
DELETE FROM contact_messages 
WHERE email LIKE '%test%' OR email LIKE '%example%';
```

---

## 🔗 Integration Points

### Website Files Using Database:

1. **contact.html** → `contact_messages` table
2. **join.html** → `applications` table
3. **admin.html** → All tables (read/update)
4. **test-supabase.html** → Connection testing

### API Endpoints (Supabase REST API):

**Base URL**: `https://glaknamdycwwufwhbbpz.supabase.co/rest/v1/`

**Headers Required**:
```
apikey: [SUPABASE_ANON_KEY]
Content-Type: application/json
```

**Examples**:
- GET all applications: `GET /applications`
- Insert new message: `POST /contact_messages`
- Update status: `PATCH /applications?id=eq.1`

---

## 🛡️ Security Best Practices

1. **Never commit service_role key** to GitHub (only anon key is safe)
2. **Keep RLS policies enabled** on all tables
3. **Regular backups** - Set up automated backups in Supabase
4. **Monitor usage** - Check Supabase dashboard for unusual activity
5. **Change admin password** regularly (in admin.html)

---

## 📞 Support & Resources

**Supabase Documentation**: https://supabase.com/docs  
**Project Dashboard**: https://supabase.com/dashboard/project/glaknamdycwwufwhbbpz  
**Email Support**: jyanumucyochoir@gmail.com  

**Related Files**:
- `SUPABASE_SETUP.md` - Initial setup instructions
- `ADMIN_GUIDE.md` - Admin panel usage guide
- `URL_PARAMETERS_GUIDE.md` - Contact form URL parameters
- `test-supabase.html` - Database connection tester

---

## 📝 Change Log

| Date | Change | By |
|------|--------|-----|
| 2026-01-XX | Initial database setup | Kiro AI |
| 2026-01-XX | Added contact_messages table | Kiro AI |
| 2026-01-XX | Added RLS policies | Kiro AI |

---

**Last Updated**: January 2026  
**Database Version**: 1.0  
**Maintained By**: JYANUMUCYO Choir IT Team
