# Admin Panel Guide for JYANUMUCYO Choir

## ✅ What's New

The admin panel now has **TWO sections**:
1. **📝 Applications** - Singer applications from the Join Us form
2. **💬 Contact Messages** - Messages from the Contact form

## 🔐 Access the Admin Panel

**URL**: http://localhost:8000/admin.html (or your live site)
**Password**: `Jyanu2025!`

## 📊 Admin Panel Features

### Tab 1: Applications

**What you can do:**
- View all singer applications
- Filter by status (Pending/Reviewed/Accepted/Rejected)
- Filter by voice part (Soprano/Alto/Tenor/Bass)
- Search by name, email, or phone
- Change application status
- View full application details
- Toggle applications on/off (enable/disable the Join Us form)

**Statistics shown:**
- Total applications
- Pending
- Reviewed
- Accepted
- Rejected

### Tab 2: Contact Messages

**What you can do:**
- View all contact form submissions
- Filter by status (Unread/Read/Replied/Archived)
- Search by name, email, or subject
- Change message status
- View full message details
- Reply to messages (via email link)

**Statistics shown:**
- Total messages
- Unread
- Read
- Replied
- Archived

## 🗂️ Managing Statuses

### Application Statuses:
1. **Pending** - New application, not yet reviewed
2. **Reviewed** - Admin has reviewed the application
3. **Accepted** - Applicant accepted to join choir
4. **Rejected** - Application declined

### Message Statuses:
1. **Unread** - New message, not yet viewed
2. **Read** - Admin has read the message
3. **Replied** - Admin has replied to the sender
4. **Archived** - Message archived for record keeping

## 💾 Database Tables Required

Make sure these tables exist in your Supabase database:

### 1. applications
```sql
CREATE TABLE public.applications (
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
```

### 2. contact_messages
```sql
CREATE TABLE public.contact_messages (
    id BIGSERIAL PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT NOT NULL,
    phone TEXT,
    subject TEXT NOT NULL,
    message TEXT NOT NULL,
    status TEXT DEFAULT 'unread',
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 3. site_settings
```sql
CREATE TABLE public.site_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

**To create these tables:**
See `SUPABASE_SETUP.md` for complete SQL with policies.

## 🎯 Workflow Examples

### Processing a Singer Application:
1. Login to admin panel
2. Click **Applications** tab (default view)
3. See new applications (status: Pending)
4. Click **View** to read full details
5. Change status to:
   - **Reviewed** - After reviewing details
   - **Accepted** - If approved to join
   - **Rejected** - If not suitable
6. Contact applicant via email/phone

### Handling Contact Messages:
1. Login to admin panel
2. Click **Contact Messages** tab
3. See new messages (status: Unread)
4. Click **View** to read full message
5. Click email address to reply
6. After replying, change status to **Replied**
7. Archive old messages by changing status to **Archived**

## 🔄 Turning Applications On/Off

**Toggle Button** (green = open, red = closed):
- **Applications Open** - Join Us form is visible to everyone
- **Applications Closed** - Join Us form is hidden from public

This is useful when you're not currently accepting new members.

## 📱 Mobile Access

The admin panel is responsive and works on:
- Desktop computers
- Tablets
- Mobile phones

## 🛠️ Troubleshooting

### "Failed to fetch" error:
1. Check internet connection
2. Verify Supabase tables exist (use test-supabase.html)
3. Ensure you're using a web server (not file://)

### No data showing:
1. Make sure tables are created in Supabase
2. Check if any applications/messages have been submitted
3. Try clicking the Refresh button

### Can't update status:
1. Check Supabase Row Level Security policies
2. Verify you have update permissions

## 📧 Support

For technical issues:
- Check SUPABASE_SETUP.md
- Use test-supabase.html to diagnose
- Email: jyanumucyochoir@gmail.com

---

**Security Note**: Never share the admin password publicly. Change it regularly by editing the `ADMIN_PASSWORD` variable in admin.html.
